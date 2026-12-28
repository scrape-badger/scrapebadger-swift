# VintedItemSummary

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **Int64** |  | 
**title** | **String** |  | 
**price** | [**VintedPrice**](VintedPrice.md) |  | 
**brandTitle** | **String** |  | [optional] 
**displayTitle** | **String** |  | [optional] 
**displaySubtitle** | **String** |  | [optional] 
**sizeTitle** | **String** |  | [optional] 
**status** | **String** |  | [optional] 
**url** | **String** |  | 
**path** | **String** |  | [optional] 
**isVisible** | **Bool** |  | [optional] [default to true]
**promoted** | **Bool** |  | [optional] [default to false]
**favouriteCount** | **Int64** |  | [optional] [default to 0]
**viewCount** | **Int64** |  | [optional] [default to 0]
**serviceFee** | **String** |  | [optional] 
**totalItemPrice** | **String** |  | [optional] 
**contentSource** | **String** |  | [optional] 
**sellerCountryCode** | **String** | Physical country of the seller, ISO-2 upper-case. Populated only when a search requests seller-country enrichment via the seller_country filter. | [optional] 
**similarityScore** | **Double** | Visual similarity to the query image, on Vinted&#39;s own scale, which has no fixed range and can change without notice. Use it only to rank items within the same response, never against a fixed threshold or across responses. Set only by search_by_image, and only when Vinted ranks the call; null otherwise, which says nothing about the item. | [optional] 
**user** | [**VintedUserSummary**](VintedUserSummary.md) |  | [optional] 
**photo** | [**VintedPhoto**](VintedPhoto.md) |  | [optional] 
**photos** | [VintedPhoto] |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


