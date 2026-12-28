

# ExtractRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **String** | The page to fetch. |  |
|**waitFor** | **String** | CSS selector to wait for before capturing (browser render). |  [optional] |
|**country** | **String** | Proxy exit country (ISO code). |  [optional] |
|**proxyTier** | [**ProxyTierEnum**](#ProxyTierEnum) | Proxy pool: simple, premium or ultra. |  [optional] |
|**extractRules** | **Map&lt;String, Object&gt;** | Field -&gt; CSS/XPath selector, e.g. {\&quot;title\&quot;: \&quot;h1\&quot;, \&quot;links\&quot;: {\&quot;selector\&quot;: \&quot;a::attr(href)\&quot;, \&quot;all\&quot;: true}}. A selector starting with \&quot;/\&quot; or \&quot;(\&quot; is XPath. |  [optional] |
|**aiExtractRules** | **Map&lt;String, String&gt;** | Field -&gt; description for the AI, e.g. {\&quot;price\&quot;: \&quot;product price\&quot;}. |  [optional] |
|**aiQuery** | **String** | Freeform question about the page. |  [optional] |
|**renderJs** | **Boolean** | Render the page in a browser first. |  [optional] |



## Enum: ProxyTierEnum

| Name | Value |
|---- | -----|
| SIMPLE | &quot;simple&quot; |
| PREMIUM | &quot;premium&quot; |
| ULTRA | &quot;ultra&quot; |



