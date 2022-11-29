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


## ElasticBestbetsLoader
