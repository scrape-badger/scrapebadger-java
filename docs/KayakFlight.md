

# KayakFlight

One itinerary.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**price** | **Double** | Price of the best offer, counted as &#x60;price_basis&#x60; of the search says. |  |
|**totalPrice** | **Double** | Price for all travelers. |  |
|**currency** | **String** | The currency of every price, as ISO 4217. |  |
|**isBest** | **Boolean** |  |  |
|**isCheapest** | **Boolean** |  |  |
|**durationMinutes** | **Long** |  |  |
|**selfTransfer** | **Boolean** | Connecting flights are on separate bookings, so baggage has to be checked in again. |  |
|**legs** | [**List&lt;KayakFlightLeg&gt;**](KayakFlightLeg.md) | The directions of the trip, in order. |  |
|**offersCount** | **Long** | How many offers there are in all. |  |
|**offers** | [**List&lt;KayakFlightOffer&gt;**](KayakFlightOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |  |
|**url** | **String** | The same page on Kayak. |  |



