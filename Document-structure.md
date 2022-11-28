
Details of the documents the loader stores in Elasticsearch

## Document type: synonyms<br>
**index:** `bestbets_v1_<datestamp>`

Fields:
name | type | notes
---|---|---
category | text | 
contentid | keyword | 
is_exact | boolean | 
is_negated | boolean | 
language | keyword | 
synonym | text | 
tokencount | integer | 

## Document type: categorydisplay<br>
**index:** `bestbets_v1_<datestamp>`

Fields:
name | type | notes
---|---|---
contentid | keyword | 
name | text | 
weight | integer | 
content | text | 


