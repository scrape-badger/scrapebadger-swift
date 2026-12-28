# AsyncAccepted

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requestId** | **String** |  | 
**status** | **String** |  | 
**retryAfterSeconds** | **Int64** |  | 
**nextAction** | [**AsyncAcceptedNextAction**](AsyncAcceptedNextAction.md) |  | 
**detail** | **String** |  | [optional] 
**callback** | **AnyCodable** | Only on a poll of a call submitted with a callback: the delivery state so far (&#x60;status&#x60;, &#x60;attempts&#x60;, &#x60;last_error&#x60;). | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


