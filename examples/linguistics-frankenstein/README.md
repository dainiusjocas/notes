# Migrate from OpenNLP to Lucene Linguistics

```shell
container run --cpus 4 --memory 4g --rm --detach \
  --name vespa \
  --publish 127.0.0.1:8080:8080 \
  --publish 127.0.0.1:4080:4080 \
  --publish 127.0.0.1:19071:19071 \
  --publish 127.0.0.1:19050:19050 \
  vespaengine/vespa:8.738.17
```

```shell
vespa deploy -w 60
```

## Check if works

```shell
echo '
{
  "id": "id:doc:doc::1",
  "fields": {
    "text": "JSON-based data's fast."
  }
}' \
| jq -c | vespa feed - -t http://localhost:4080/
```

```shell
cat doc.json | jq -c | vespa feed - -t http://localhost:8080/
```

```shell
vespa query 'select * from sources * where true limit 1' \
  'presentation.summary=tokens' \
  -t http://localhost:8080 | jq '.root.children[0].fields'
```
```json
{
  "sddocname": "doc",
  "text": "JSON-based data fast.",
  "text_tokens": [
    "json",
    "base",
    "data",
    "fast"
  ]
}


```

Now let's pass the same text through Lucene Linguistics:
```shell
echo '
{
  "id": "id:doc:doc::1",
  "fields": {
    "text": "JSON-based data fast."
  }
}' \
| jq -c | vespa feed - -t http://localhost:4080/
```

```shell
vespa query 'select * from sources * where true limit 1' \
  'presentation.summary=tokens' \
  -t http://localhost:4080 | jq '.root.children[0].fields'
```
