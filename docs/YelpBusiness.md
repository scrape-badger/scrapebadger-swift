# YelpBusiness

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**position** | **Int64** | 1-based place in Yelp&#39;s organic order across pages (page 2 starts at 11): Yelp&#39;s own number where it numbers the results; services searches are unnumbered and keep Yelp&#39;s order. For ads, the slot order. | 
**isAd** | **Bool** |  | 
**id** | **String** | Yelp encrypted business ID. | 
**alias** | **String** | Business slug used in /biz/&lt;alias&gt;. | 
**name** | **String** |  | 
**url** | **String** |  | 
**rating** | **Double** |  | [optional] 
**reviewCount** | **Int64** |  | [optional] 
**price** | **String** | Price symbols as shown, e.g. $$. | [optional] 
**priceLevel** | **Int64** |  | [optional] 
**categories** | [YelpCategory] |  | [optional] 
**neighborhoods** | **[String]** |  | [optional] 
**address** | **String** | Street line as shown on the card. | [optional] 
**city** | **String** |  | [optional] 
**phone** | **String** | Shown on sponsored cards only. | [optional] 
**timezone** | **String** |  | [optional] 
**openingHours** | [YelpHours] |  | [optional] 
**snippet** | **String** | Short excerpt, not a full review. | [optional] 
**snippetType** | **String** |  | [optional] 
**highlights** | **[String]** |  | [optional] 
**tags** | **[String]** |  | [optional] 
**photos** | **[String]** |  | [optional] 
**alternateNames** | **[String]** |  | [optional] 
**isServiceAreaBusiness** | **Bool** |  | [optional] 
**isYelpGuaranteed** | **Bool** |  | [optional] 
**hasVerifiedLicense** | **Bool** |  | [optional] 
**adPlacement** | **String** | Ads only: Yelp&#39;s ad slot. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


