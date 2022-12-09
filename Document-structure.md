
Details of the documents the loader stores in Elasticsearch

<details><summary>Document type details</summary>

## synonyms<br>
**index:** `bestbets_v1_<datestamp>`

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

## categorydisplay<br>
**index:** `bestbets_v1_<datestamp>`

Fields:
name | type | notes
---|---|---
contentid | keyword | Identifier pairing a synonym with a category display
name | text | 
weight | integer | 
content | text | 

</details>
