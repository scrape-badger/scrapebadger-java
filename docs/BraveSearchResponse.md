

# BraveSearchResponse


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**query** | **String** |  |  |
|**country** | **String** |  |  |
|**uiLanguage** | **String** |  |  |
|**safeSearch** | **String** |  |  |
|**resultCount** | **Long** |  |  |
|**results** | **List&lt;BraveResult&gt;** |  |  |
|**queryInfo** | **Map&lt;String, Object&gt;** | How Brave read the query (original and altered query, spellcheck, related queries, operators, safesearch) and the &#x60;applied_preferences&#x60;. |  |
|**sourceUrl** | **String** | The Brave Search results page for the same request. |  |
|**fetchedAt** | **String** |  |  |
|**fetchedUtc** | **Double** |  |  |
|**page** | **Long** |  |  |
|**hasNext** | **Boolean** |  |  |
|**nextPage** | **Long** |  |  [optional] |
|**faq** | **List&lt;Map&lt;String, Object&gt;&gt;** |  |  [optional] |
|**discussions** | **List&lt;BraveResult&gt;** |  |  [optional] |
|**videos** | **List&lt;BraveResult&gt;** |  |  [optional] |
|**news** | **List&lt;BraveResult&gt;** |  |  [optional] |
|**images** | **List&lt;BraveResult&gt;** |  |  [optional] |
|**relatedSearches** | **List&lt;Map&lt;String, String&gt;&gt;** |  |  [optional] |
|**richBlocks** | **Map&lt;String, Object&gt;** |  |  [optional] |



