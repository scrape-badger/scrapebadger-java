

# KayakFlightSearch

One page of a flight search.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**market** | **String** | The country site asked. |  |
|**currency** | **String** | The currency of every price, as ISO 4217. |  |
|**tripType** | **String** |  |  |
|**legs** | [**List&lt;KayakSearchedLeg&gt;**](KayakSearchedLeg.md) | The directions of the trip, in order. |  |
|**passengers** | [**KayakPassengers**](KayakPassengers.md) | The travelers Kayak searched for. |  |
|**priceBasis** | **String** | What &#x60;price&#x60; counts: &#x60;per_person&#x60;, or &#x60;total&#x60; for all travelers, which Kayak uses when a lap infant travels. |  |
|**priceTrend** | **String** | Kayak&#39;s advice: buy, wait or undecided; null without one. |  |
|**complete** | **Boolean** | False when Kayak was still adding flights at the time limit (&#x60;max_wait&#x60;). |  |
|**totalResults** | **Long** | Results of the search before filters. |  |
|**filteredResults** | **Long** | Results left by the filters. |  |
|**page** | **Long** | The page, from 1. |  |
|**limit** | **Long** |  |  |
|**priceSummary** | [**KayakPriceSummary**](KayakPriceSummary.md) |  |  |
|**flights** | [**List&lt;KayakFlight&gt;**](KayakFlight.md) |  |  |
|**filters** | [**KayakFlightFilters**](KayakFlightFilters.md) | The values each filter can take in this search, with how many results have them and the lowest price. |  |
|**url** | **String** | The same page on Kayak. |  |



