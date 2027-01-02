

# KayakHotelSearch

One page of a hotel search.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**market** | **String** | The country site asked. |  |
|**currency** | **String** | The currency of every price, as ISO 4217. |  |
|**destination** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
|**checkIn** | **String** |  |  |
|**checkOut** | **String** |  |  |
|**nights** | **Long** | Nights of the stay. |  |
|**complete** | **Boolean** |  |  |
|**totalResults** | **Long** | Results of the search before filters. |  |
|**filteredResults** | **Long** | Results left by the filters. |  |
|**page** | **Long** | The page, from 1. |  |
|**hotels** | [**List&lt;KayakHotel&gt;**](KayakHotel.md) |  |  |
|**filters** | [**KayakHotelFilters**](KayakHotelFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |  |
|**url** | **String** | The same page on Kayak. |  |



