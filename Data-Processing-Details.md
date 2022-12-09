## GithubBestbetsSource

The `GithubBestbetsSource::getRecords` method retrieves a collection of `BestBetsCategory` documents from the [content repository](https://github.com/NCIOCPL/bestbets-content).

Each of these documents has the structure:

```xml
<?xml version="1.0" encoding="utf-8"?>
<cde:BestBetsCategory xsi:schemaLocation="http://www.example.org/CDESchema CDESchema.xsd"
    xmlns:cde="http://www.example.org/CDESchema"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <CategoryId><!-- ID (integer) --></CategoryId>
    <CategoryName><![CDATA[ Category name -- essentially, a title. ]]></CategoryName>
    <CategoryWeight>11</CategoryWeight>
    <IsExactMatch>true</IsExactMatch>
    <Language>en</Language>
    <Display>true</Display>
    <IncludeSynonyms>
       <!-- List of <synonym /> entries to potentially match -->
    </IncludeSynonyms>
    <ExcludeSynonyms>
       <!-- List of <synonym /> entries to explicitly never match -->
    </ExcludeSynonyms>
    <CategoryDisplay>
        <![CDATA[HTML Snippet describing the category]]>
    </CategoryDisplay>
</cde:BestBetsCategory>	
```

Each `<synonym />` entry in the `IncludeSynonyms` and `ExcludeSynonyms` lists has the structure
 
```xml
<synonym IsExactMatch="true"><![CDATA[ word or phrase ]]></synonym>
```

The `GithubBestbetsSource::getRecords` method returns these documents as an array of `Object` with the structure

```
{
    categoryID: CategoryId,           // /CategoryId
    categoryName: CategoryName,       // /CategoryName
    categoryWeight: CategoryWeight,   // /CategoryWeight (integer)
    isExactMatch: IsExactMatch,       // /IsExactMatch (boolean)
    language: Language,               // /Language
    display: Display,                 // /Display (boolean)
    includeSynonyms: IncludeSynonyms, // /IncludeSynonyms (array of synonym objects)
    excludeSynonyms: ExcludeSynonyms  // /ExcludeSynonyms (array of synonym objects)
    categoryDisplay: CategoryDisplay  // /CategoryDisplay
}
```

The `synonym` objects in `IncludeSynonyms` and `ExcludeSynonyms` have the structure:

```
{
    name: "some string",     // Value of the synonym element
    isExactMatch: boolean    // Value of the synonym element's IsExactMatch attribute
}
```

## CategoryToMatchTransformer

The pipeline processor splits the return from `GithubBestbetsSource::getRecords` into individual records and passes them to `CategoryToMatchTransformer::transform`.

The `transform` method returns an array of objects, in this order:

1. A "Category" record.
1. One "synonym" record for each item in the input object's `includeSynonyms` array.
1. One "synonym" record for each item in the input object's `excludeSynonyms` array.

All records in the array have _**almost**_ the same structure. The category record has an additional `categoryDisplay` field.

field name | type | Notes
:--|---|:--
isCategory | boolean | `true` for the category record, `false` otherwise
category   | string  | Category name, from the input's categoryName field.
weight     | integer | From the input's categoryWeight field.
contentID  | integer | From the input's categoryID field.
synonym    | string  | For the category record, the value from input's `categoryName` field. For synonyms, the value from the synonym's `name` field.
language   | string  | From the input's language field.
isNegated  | boolean | `true` for synonyms from the input object's `excludeSynonyms` array, `false` otherwise.
isExact    | boolean | For the category record, the value from the category `isExactMatch` field. For a synonym, the value of the synonym's `isExactMatch` field.
tokenCount | integer | The number of tokens in the current record's `synonym` field (calculated via Elasticsearch).
categoryDisplay | string | The value of the category's categoryDisplay field.  **ONLY PRESENT FOR THE CATEGORY RECORD.**



## ElasticBestbetsLoader

The entire collection of records returned from the transformation step are passed to `ElasticBestbetsLoader::loadRecord` to be loaded into Elasticsearch.

The collection's category display record is stored in Elasticsearch as a `categorydisplay` document. For this document, a subset of the fields are stored, with these names:

source field | name in Elasticsearch
---|---
contentID | contentid
category | name
weight | weight
categoryDisplay | content

The collection's remaining records (the synonyms) are stored as `synonyms` documents. (**Note:** The document type is indeed plural.) For this document type, fields are stored with these names:

source field | name in Elasticsearch
---|---
category | category
contentID | contentid
synonym | synonym
language | language
isNegated | is_negated
isExact | is_exact
tokenCount | tokencount

**Shared field values**
* The `contentid` fields in both types are from the same source and are stored identically.
* Although the `categorydisplay` type's `name` field and the `synonym` type's `category` field are from the same source, they are not stored identically. `name` is not indexed and `category` uses the `nostem` analyzer.

