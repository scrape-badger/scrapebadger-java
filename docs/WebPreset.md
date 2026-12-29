

# WebPreset

A host's preset.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**host** | **String** | The host the preset is for. |  |
|**mode** | [**ModeEnum**](#ModeEnum) | none: no preset. recommended: your own parameters win over it. enforced: the settings in locked always apply. |  |
|**locked** | [**List&lt;LockedEnum&gt;**](#List&lt;LockedEnum&gt;) | The groups of settings a request cannot change on this host. |  |
|**preset** | [**WebPresetSettings**](WebPresetSettings.md) | The recommended settings, or null when there is no preset. |  |
|**rendering** | [**WebPresetSettings**](WebPresetSettings.md) | What a request that renders runs on instead, on a host whose preset is a plain request; null when nothing special is known. |  [optional] |
|**successRate** | **Double** | Share of recent requests with this preset that returned the page (0 to 1), or null when there were too few. |  |
|**requests** | **Long** | How many recent requests success_rate is over; 0 when it is null. |  |



## Enum: ModeEnum

| Name | Value |
|---- | -----|
| NONE | &quot;none&quot; |
| RECOMMENDED | &quot;recommended&quot; |
| ENFORCED | &quot;enforced&quot; |



## Enum: List&lt;LockedEnum&gt;

| Name | Value |
|---- | -----|
| ENGINE | &quot;engine&quot; |
| PROXY | &quot;proxy&quot; |
| COUNTRY | &quot;country&quot; |
| HEADERS | &quot;headers&quot; |



