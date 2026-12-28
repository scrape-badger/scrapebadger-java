

# VintedImageSearchRequest

Search by exactly one public image URL or base64-encoded image.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**imageUrl** | **String** | Public HTTP(S) image URL. Supply exactly one of image_url or image_base64. |  [optional] |
|**imageBase64** | **String** | JPEG, PNG or WebP, at most 5 MiB decoded. Bare base64 or a data:image/...;base64 URL. |  [optional] |
|**market** | **String** | Vinted market code; uk aliases gb |  [optional] |
|**page** | **Long** |  |  [optional] |
|**perPage** | **Long** |  |  [optional] |
|**priceFrom** | **Double** |  |  [optional] |
|**priceTo** | **Double** |  |  [optional] |
|**brandIds** | **String** | Comma-separated brand IDs |  [optional] |
|**catalogIds** | **String** | Comma-separated category IDs |  [optional] |
|**colorIds** | **String** | Comma-separated color IDs |  [optional] |
|**sizeIds** | **String** | Comma-separated size IDs |  [optional] |
|**materialIds** | **String** | Comma-separated material IDs |  [optional] |
|**statusIds** | **String** | Comma-separated condition IDs |  [optional] |
|**time** | **Long** | Pagination time from the preceding page |  [optional] |
|**searchSessionId** | **String** | Reuse across pages of one search |  [optional] |



