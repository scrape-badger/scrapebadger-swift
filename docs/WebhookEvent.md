# WebhookEvent

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | **String** |  | 
**requestId** | **String** |  | 
**batchId** | **String** | Set for an item of &#x60;POST /v1/batch&#x60;. | 
**status** | **Int64** | The call&#39;s own HTTP status. | 
**headers** | **[String: String]** | The call&#39;s kept response headers, lower-case (content-type, x-credits-used, x-request-duration-ms). | 
**resultUrl** | **String** |  | 
**resultExpiresAt** | **Int64** | Unix time. | 
**bodySize** | **Int64** |  | 
**body** | **AnyCodable** | The call&#39;s body: parsed JSON for a JSON response, else text; null when omitted. | 
**bodyOmitted** | **Bool** | Present (true) when the body was over 1 MB: fetch &#x60;result_url&#x60;. | [optional] 
**attempt** | **Int64** |  | 
**sentAt** | **Int64** | Unix time of this attempt. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


