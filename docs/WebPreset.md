# WebPreset

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **String** | The host the preset is for. | 
**mode** | **String** | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. | 
**locked** | **[String]** | The groups of settings a request cannot change on this host. | 
**preset** | [**WebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. | 
**rendering** | [**WebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. | [optional] 
**successRate** | **Double** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. | 
**requests** | **Int64** | How many recent requests success_rate is over; 0 when it is null. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


