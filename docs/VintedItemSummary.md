

# VintedItemSummary

An item as search, image search and wardrobe listings return it.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **Long** |  |  |
|**title** | **String** |  |  |
|**price** | [**VintedPrice**](VintedPrice.md) |  |  |
|**brandTitle** | **String** |  |  [optional] |
|**displayTitle** | **String** |  |  [optional] |
|**displaySubtitle** | **String** |  |  [optional] |
|**sizeTitle** | **String** |  |  [optional] |
|**status** | **String** |  |  [optional] |
|**url** | **String** |  |  |
|**path** | **String** |  |  [optional] |
|**isVisible** | **Boolean** |  |  [optional] |
|**promoted** | **Boolean** |  |  [optional] |
|**favouriteCount** | **Long** |  |  [optional] |
|**viewCount** | **Long** |  |  [optional] |
|**serviceFee** | **String** |  |  [optional] |
|**totalItemPrice** | **String** |  |  [optional] |
|**contentSource** | **String** |  |  [optional] |
|**sellerCountryCode** | **String** | Physical country of the seller, ISO-2 upper-case. Populated only when a search requests seller-country enrichment via the seller_country filter. |  [optional] |
|**similarityScore** | **Double** | Visual similarity to the query image, on Vinted&#39;s own scale, which has no fixed range and can change without notice. Use it only to rank items within the same response, never against a fixed threshold or across responses. Set only by search_by_image, and only when Vinted ranks the call; null otherwise, which says nothing about the item. |  [optional] |
|**user** | [**VintedUserSummary**](VintedUserSummary.md) |  |  [optional] |
|**photo** | [**VintedPhoto**](VintedPhoto.md) |  |  [optional] |
|**photos** | [**List&lt;VintedPhoto&gt;**](VintedPhoto.md) |  |  [optional] |



