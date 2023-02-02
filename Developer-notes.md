## Use `curl` against Elasticsearch's `/_analyze` endpoint

```
$ curl http://localhost:9200/bestbets_v1/_analyze -H 'Content-Type: application/json'  \
      --data '{ "analyzer": "nostem", "text": "Lo que usted necesita saber sobre™ el cáncer" }'
```
(Add `?pretty=true` to the URL to make it easier to read.)

This requires you to first load data via `integration-tests/bin/load-integration-data.sh` in order to create the index and set up the analysis rules.

## Updating large JSON blobs:

When comparing old and new files, the metadata for the elements in the `hits` array is irrelevant. We can leverage karate to extract data from new and saved responses in order to make it easier to compare them. 

e.g. to update `smoketest-synonyms-blob.json` for `smoketest.feature`

1. Load integration data into Elasticsearch
2. Retrieve the potential new data:
```
curl http://localhost:9200/bestbets_v1/_search?pretty -H 'Content-Type: application/json'
        --data '{"query":{"term": { "record_type": "synonyms" } }, "size": 9000}' > features/smoketest-synonyms-blob-new.json
```
3. Create a `helper.feature` file:
```gherkin
Feature: I want to leverage karate to do some stuff.

  Scenario: I want to extract some arrays from JSON blobs and sort them.

    * def blob1 = read('smoketest-synonyms-blob.json')
    * def sorted = karate.sort(blob1.hits.hits, x => x._id)
    * def oldstuff = get sorted[*]._source
    * karate.write(oldstuff, 'old.json')

    * def blob2 = read('smoketest-synonyms-blob-new.json')
    * def sorted2 = karate.sort(blob2.hits.hits, x => x._id)
    * def newstuff = get sorted2[*]._source
    * karate.write(newstuff, 'new.json')
```
4. Run `bin/karate features/helper.feature`  This will generate an `old.json` and a `new.json` (they'll be in the `target` directory) with both files sorted by the original `_id` element and the (irrelevant) metadata stripped away.
5. Compare with your favorite diffing tool. If the files are a match, the contents of `smoketest-synonyms-blob-new.json` may be used to replace `smoketest-synonyms-blob.json`.

Similar steps should be usable for other data files.
