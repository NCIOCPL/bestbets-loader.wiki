## Background

In versions 5.x and earlier, Elasticsearch allowed a single index to include multiple document types. Best Bets uses this capability to separate `synonym` and `category` documents. Although there is some overlap, each document type only contains the values used by the front end.  (The [Document structure](Document-structure) and [Data Processing Details](Data-Processing-Details) pages contain details of how Best Bets XML documents are mapped into Elasticsearch documents.)

In versions 6.x and later, Elasticsearch removes the separate document types. We therefore need to update the loader and change the way data is stored. (Regardless of approach, the Best Bets API will also need to be updated.)

## As-is

Under Elasticsearch 5.x, records are stored as one of two distinct document types:

```mermaid
classDiagram

class categorydisplay {
    contentid
    name
    weight
    content
}

class synonyms {
    category
    contentid
    synonym
    language
    is_negated
    is_exact
    tokencount
}

```

* The `contentid` fields in both types are from the same source.
* Although the `categorydisplay` type's `name` field and the `synonyms` type's `category` field are from the same source, they are not stored identically. `name` is not indexed and `category` uses the `nostem` analyzer.

## Proposed Change

In Elasticsearch, define the index to use the union of the existing fields, with the addition of a new `record_type` field to designate which type of record is being stored.

Specifically:

* The `record_type` field may have a value of either `categoryDisplay` or `synonym`.
* The `name` and `category` fields maintain their current, separate definitions.
* Only the fields used by the specific record type are stored.
* For `categoryDisplay` documents, the Elasticsearch document ID continues to mirror the document's content ID.
* For `synonyms` documents, the Elasticsearch document ID continues to be the parent document's content ID combined with the document's sequential position in the list of synonyms.

<details><summary>Proposed mapping file (click me)</summary>

```json
    {
      "mappings": {
        "properties": {
          "category": {
            "type": "text",
            "analyzer": "nostem"
          },
          "name": {
            "type": "text",
            "index": "false"
          },
          "contentid": {
            "type": "keyword"
          },
          "record_type": {
            "type": "keyword"
          },
          "is_exact": {
            "type": "boolean"
          },
          "is_negated": {
            "type": "boolean"
          },
          "language": {
            "type": "keyword"
          },
          "synonym": {
            "type": "text",
            "analyzer": "nostem"
          },
          "tokencount": {
            "type": "integer"
          },
          "weight": {
            "type": "integer",
            "index": "false"
          },
          "content": {
            "type": "text",
            "index": "false"
          }
        }
      }
    }
```
</details>

```mermaid
classDiagram

class BestBetsRecord {
    category
    name
    contentid
    record_type
    synonym
    language
    is_negated
    is_exact
    tokencount
    weight
    content
}

```

In the [API](https://github.com/NCIOCPL/r4r-api), this leads to a class structure similar to this:

```mermaid

classDiagram
BestBetsRecord <|-- BestBetsMatch
BestBetsRecord <|-- BestBetsCategoryDisplay

class BestBetsRecord {
    string ContentID
    BestBetsRecordType RecordType
}

class BestBetsRecordType {
    Synonym
    Category
}

class BestBetsMatch {
    string Category
    string Synonym
    string Language
    bool IsNegated
    bool IsExact
    int TokenCount
}

class BestBetsCategoryDisplay {
    string Name
    string ID
    string HTML
    int Weight
}


```

* Record type of `synonym` is class `BestBetsMatch`.
* Record type of `categorydisplay` is class `BestBetsCategoryDisplay`.


Queries are modified as follows:
* The document type is removed from the query path.
* Queries documents add a `must` criterion for `{"term": {"record_type": <value> }}` where `<value>` is the specific value type being queried.

