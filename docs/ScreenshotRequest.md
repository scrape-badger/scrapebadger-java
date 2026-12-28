

# ScreenshotRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**url** | **String** | The page to fetch. |  |
|**waitFor** | **String** | CSS selector to wait for before capturing (browser render). |  [optional] |
|**country** | **String** | Proxy exit country (ISO code). |  [optional] |
|**proxyTier** | [**ProxyTierEnum**](#ProxyTierEnum) | Proxy pool: simple, premium or ultra. |  [optional] |
|**fullPage** | **Boolean** | Capture the whole scrollable page instead of the viewport. |  [optional] |
|**width** | **Long** | Viewport width in pixels. |  [optional] |
|**height** | **Long** | Viewport height in pixels. |  [optional] |



## Enum: ProxyTierEnum

| Name | Value |
|---- | -----|
| SIMPLE | &quot;simple&quot; |
| PREMIUM | &quot;premium&quot; |
| ULTRA | &quot;ultra&quot; |



