# BraveSearchResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **String** |  | 
**country** | **String** |  | 
**uiLanguage** | **String** |  | 
**safeSearch** | **String** |  | 
**resultCount** | **Int** |  | 
**results** | [BraveResult] |  | 
**queryInfo** | **[String: AnyCodable]** | How Brave read the query (original and altered query, spellcheck, related queries, operators, safesearch) and the &#x60;applied_preferences&#x60;. | 
**sourceUrl** | **String** | The Brave Search results page for the same request. | 
**fetchedAt** | **String** |  | 
**fetchedUtc** | **Double** |  | 
**page** | **Int** |  | 
**hasNext** | **Bool** |  | 
**nextPage** | [**NextPage**](NextPage.md) |  | [optional] 
**faq** | [[String: AnyCodable]] |  | [optional] 
**discussions** | [BraveResult] |  | [optional] 
**videos** | [BraveResult] |  | [optional] 
**news** | [BraveResult] |  | [optional] 
**images** | [BraveResult] |  | [optional] 
**relatedSearches** | [[String: String]] |  | [optional] 
**richBlocks** | **[String: AnyCodable]** |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


