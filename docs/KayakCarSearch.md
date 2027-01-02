

# KayakCarSearch

One page of a car search.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**market** | **String** | The country site asked. |  |
|**currency** | **String** | The currency of every price, as ISO 4217. |  |
|**pickUp** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
|**dropOff** | [**KayakPlaceRef**](KayakPlaceRef.md) |  |  |
|**pickUpAt** | **String** |  |  |
|**dropOffAt** | **String** |  |  |
|**days** | **Long** | Days of the rental. |  |
|**complete** | **Boolean** |  |  |
|**totalResults** | **Long** | Results of the search before filters. |  |
|**filteredResults** | **Long** | Results left by the filters. |  |
|**page** | **Long** | The page, from 1. |  |
|**limit** | **Long** |  |  |
|**cars** | [**List&lt;KayakCar&gt;**](KayakCar.md) |  |  |
|**filters** | [**KayakCarFilters**](KayakCarFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |  |
|**url** | **String** | The same page on Kayak. |  |



