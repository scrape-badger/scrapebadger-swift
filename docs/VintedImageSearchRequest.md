# VintedImageSearchRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**imageUrl** | **String** | Public HTTP(S) image URL. Supply exactly one of image_url or image_base64. | [optional] 
**imageBase64** | **String** | JPEG, PNG or WebP, at most 5 MiB decoded. Bare base64 or a data:image/...;base64 URL. | [optional] 
**market** | **String** | Vinted market code; uk aliases gb | [optional] [default to "fr"]
**page** | **Int64** |  | [optional] [default to 1]
**perPage** | **Int64** |  | [optional] [default to 20]
**priceFrom** | **Double** |  | [optional] 
**priceTo** | **Double** |  | [optional] 
**brandIds** | **String** | Comma-separated brand IDs | [optional] 
**catalogIds** | **String** | Comma-separated category IDs | [optional] 
**colorIds** | **String** | Comma-separated color IDs | [optional] 
**sizeIds** | **String** | Comma-separated size IDs | [optional] 
**materialIds** | **String** | Comma-separated material IDs | [optional] 
**statusIds** | **String** | Comma-separated condition IDs | [optional] 
**time** | **Int64** | Pagination time from the preceding page | [optional] 
**searchSessionId** | **String** | Reuse across pages of one search | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


