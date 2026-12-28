

# WebhookEvent

The `request.completed` webhook. Signed: `X-ScrapeBadger-Signature` is `sha256=` + hex HMAC-SHA256 of the raw body with the account's webhook secret (`GET /v1/account/webhook-secret`). Deliveries can repeat: deduplicate on `request_id`.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**event** | [**EventEnum**](#EventEnum) |  |  |
|**requestId** | **String** |  |  |
|**batchId** | **String** | Set for an item of &#x60;POST /v1/batch&#x60;. |  |
|**status** | **Long** | The call&#39;s own HTTP status. |  |
|**headers** | **Map&lt;String, String&gt;** | The call&#39;s kept response headers, lower-case (content-type, x-credits-used, x-request-duration-ms). |  |
|**resultUrl** | **String** |  |  |
|**resultExpiresAt** | **Long** | Unix time. |  |
|**bodySize** | **Long** |  |  |
|**body** | **Object** | The call&#39;s body: parsed JSON for a JSON response, else text; null when omitted. |  |
|**bodyOmitted** | **Boolean** | Present (true) when the body was over 1 MB: fetch &#x60;result_url&#x60;. |  [optional] |
|**attempt** | **Long** |  |  |
|**sentAt** | **Long** | Unix time of this attempt. |  |



## Enum: EventEnum

| Name | Value |
|---- | -----|
| REQUEST_COMPLETED | &quot;request.completed&quot; |



