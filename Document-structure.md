
Details of the documents the loader stores in Elasticsearch

## Document type: synonyms<br>
**index:** `bestbets_v1_<datestamp>`

The unique ID in Elasticsearch is the parent document's CategoryId ID combined with the individual synonym's location in the list of synonyms (e.g. `36268_3`).

Fields:
name | type | notes
---|---|---
category | text | 
contentid | keyword | Identifier pairing a synonym with a category display
is_exact | boolean | 
is_negated | boolean | If true, this is a synonym to include in lookups. If false, the synonym is explicitly excluded.
language | keyword | The synonym's language
synonym | text | 
tokencount | integer | 

## Document type: categorydisplay<br>
**index:** `bestbets_v1_<datestamp>`

The unique ID in Elasticsearch is the parent document's CategoryId ID (e.g. `36268`).

Fields:
name | type | notes
---|---|---
contentid | keyword | Identifier pairing a synonym with a category display
name | text | 
weight | integer | 
content | text | 


