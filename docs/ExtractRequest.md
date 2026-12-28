# ExtractRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | The page to fetch. | 
**waitFor** | **String** | CSS selector to wait for before capturing (browser render). | [optional] 
**country** | **String** | Proxy exit country (ISO code). | [optional] 
**proxyTier** | **String** | Proxy pool: simple, premium or ultra. | [optional] [default to .simple]
**extractRules** | **[String: AnyCodable]** | Field -&gt; CSS/XPath selector, e.g. {\&quot;title\&quot;: \&quot;h1\&quot;, \&quot;links\&quot;: {\&quot;selector\&quot;: \&quot;a::attr(href)\&quot;, \&quot;all\&quot;: true}}. A selector starting with \&quot;/\&quot; or \&quot;(\&quot; is XPath. | [optional] 
**aiExtractRules** | **[String: String]** | Field -&gt; description for the AI, e.g. {\&quot;price\&quot;: \&quot;product price\&quot;}. | [optional] 
**aiQuery** | **String** | Freeform question about the page. | [optional] 
**renderJs** | **Bool** | Render the page in a browser first. | [optional] [default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


