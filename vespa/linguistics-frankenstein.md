---
thumbnail: _static/linguistics-frankenstein.png
title: Migrating from OpenNLP to LuceneLinguistics
date: 2026-11-20
---

## TL;DR: migrating to Lucene Linguistics has a fast path!

## Context

The question which Vespa Linguistics implementation to use is typically not the first one in the Vespa adoption story[^linguistics].
OpenNLP ships by default and works out of the box doing seemingly the right thing.
But once you need some clever trickery to process text, you learn pretty fast that OpenNLP linguistics provide almost no configuration options: no stopword lists, no synonyms, etc.

Given that there can be one active `Linguistics` in a container cluster[^cluster], how to switch `Linguistics` implementations?
If you switch linguistics libraries on a live system you might get into inconsistent matching because index is already full of tokens[^tokens].
This means that a clean switch typically means performing a pretty involved migration dance[^dance].
Can we avoid the complexities?

[^cluster]: each container cluster can have different linguistics active.
[^tokens]: Of course, you might try to make two separate linguistics work as similarly as possible and **hope** that it is going to work, but hope is not the business we're in.
[^dance]: The migration typically involves setting up a completely new Vespa deployment, feeding all the data into the new Vespa, doing dual writes for behavioral data and then gradually shifting the traffic.
[^linguistics]: But the selection of the linguistics is highly consequential.

## The Trick

Wrap OpenNLP linguistics into a Lucene Linguistics tokenizer[^trick].

Then migrating to a Lucene Linguistics can be done in place with steps:
1. For existing fields configure Lucene Linguistics profile to use a tokenizer that wraps your linguistics so that it produces byte identical tokens.
2. For new fields create new profiles etc.
3. Hydrate the new fields with data from the old fields by reindexing.
4. Migrate queries to the new fields.

% This is possible because you leverage the separation between the document structure that is fed to Vespa and [synthetic](./nested-data-modeling.md) fields that are used for matching and ranking.

This is a good example of what "more powerful" means: you can express other things with a more powerful thing 💪.

[^trick]: Of course, we can go balls out and roll out a custom Linguistics implementation that wraps OpenNLP linguistics to produce byte identical tokens but now it is your problem to implement the needed features.

## Prototype

To make sure that Lucene linguistics produces identical tokens, setup Vespa this way:
- two content clusters with same structured indices
- one container cluster that is configured to use Lucene Linguistics that wraps OpenNLP
- one container cluster is configured to use OpenNLP Linguistics
- both container clusters should have identical functionality except for linguistics.

Did you know that the default Vespa routing before sending document to the content cluster, sends the document to the container cluster that is configured in the content cluster?

Now you can feed data into the content cluster through both linguistics, check the indexed tokens.
Once the tokens are identical, go and test query handling.

Once you are happy with the results, kill the OpenNLP container cluster and just use Lucene Linguistics as you please.

## FAQ

Q: what if my project is not maven-based?
A: You can just grab this jar, put it into the `components/` directory and start tinkering.

Q: Any other way?
A: Your custom linguistics can get the job done. You just need to invest a way to configure how tokens are produced under language/profile. Exactly what Lucene Linguistics already provides.

Q:


E.g., you need elementwise BM25 scores on some array of arrays of identifier that have some characters which OpenNLP splits on.
You might try to replace those chars by some other chars with indexing script, but what to do with queries?
