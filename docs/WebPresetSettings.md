

# WebPresetSettings

The settings recommended for a host.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**engine** | [**EngineEnum**](#EngineEnum) | http is a plain request; browser renders the page. |  |
|**proxyTier** | [**ProxyTierEnum**](#ProxyTierEnum) | Proxy tier. |  |
|**country** | **String** | ISO 3166-1 alpha-2 proxy country, or null when any works. |  |
|**antiBot** | **Boolean** | Whether anti-bot bypass is on. |  |
|**credits** | **Long** | What a plain request with these settings usually costs. |  |



## Enum: EngineEnum

| Name | Value |
|---- | -----|
| AUTO | &quot;auto&quot; |
| HTTP | &quot;http&quot; |
| BROWSER | &quot;browser&quot; |



## Enum: ProxyTierEnum

| Name | Value |
|---- | -----|
| SIMPLE | &quot;simple&quot; |
| PREMIUM | &quot;premium&quot; |
| ULTRA | &quot;ultra&quot; |



