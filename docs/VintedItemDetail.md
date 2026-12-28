# VintedItemDetail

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
**description** | **String** |  | [optional] 
**catalogId** | **Int64** |  | [optional] 
**color1** | **String** |  | [optional] 
**color2** | **String** |  | [optional] 
**packageSizeId** | **Int64** |  | [optional] 
**isFavourite** | **Bool** |  | [optional] [default to false]
**canBuy** | **Bool** |  | [optional] [default to true]
**canBundle** | **Bool** |  | [optional] [default to false]
**canReserve** | **Bool** |  | [optional] [default to false]
**instantBuy** | **Bool** |  | [optional] [default to false]
**isHidden** | **Bool** |  | [optional] [default to false]
**isReserved** | **Bool** |  | [optional] [default to false]
**isClosed** | **Bool** |  | [optional] [default to false]
**seller** | [**VintedSellerSummary**](VintedSellerSummary.md) |  | [optional] 
**sizeId** | **Int64** |  | [optional] 
**statusId** | **Int64** |  | [optional] 
**brandId** | **Int64** |  | [optional] 
**category** | **[String]** |  | [optional] 
**uploadDate** | **String** | Vinted&#39;s own &#39;listed&#39; wording, localised and relative (&#39;9 uur geleden&#39;, &#39;Il y a 2 heures&#39;). Some markets render it with no number at all (&#39;godziny&#39;), so it cannot be parsed into a date -- use uploaded_at. | [optional] 
**uploadedAt** | **String** | Approximate absolute upload time, ISO 8601 UTC (e.g. &#39;2026-09-23T11:28:44Z&#39;), derived from the earliest photo Vinted timestamps, since the listing itself carries no creation time. It is approximate in both directions: replacing a photo after listing moves it later, and a photo uploaded before publishing can predate the listing by about 30 minutes. Null when Vinted stamps no photo. Item detail only -- search and image search responses carry no photo timestamps. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


