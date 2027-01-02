

# KayakHotel

One property of a search.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**hotelId** | **Long** |  |  |
|**name** | **String** |  |  |
|**propertyType** | **String** |  |  |
|**stars** | **Double** |  |  |
|**rating** | [**KayakRating**](KayakRating.md) |  |  |
|**pricePerNight** | **Double** | Price of a night, before taxes. |  |
|**totalPrice** | **Double** | Price of the whole stay, with taxes and fees. |  |
|**highestPricePerNight** | **Double** | The highest price Kayak has seen for this hotel, null when it has none. |  |
|**savingsPercent** | **Double** | How far Kayak says the price is below the usual one, null when it is not. |  |
|**currency** | **String** | The currency of every price, as ISO 4217. |  |
|**latitude** | **Double** |  |  |
|**longitude** | **Double** |  |  |
|**city** | **String** |  |  |
|**neighborhood** | **String** |  |  |
|**distance** | **String** | Distance as the site writes it. |  |
|**brand** | **String** |  |  |
|**phone** | **String** |  |  |
|**websiteUrl** | **String** |  |  |
|**description** | **String** |  |  |
|**amenities** | [**List&lt;KayakNamedCode&gt;**](KayakNamedCode.md) |  |  |
|**images** | **List&lt;String&gt;** |  |  |
|**offersCount** | **Long** | How many offers there are in all. |  |
|**offers** | [**List&lt;KayakHotelOffer&gt;**](KayakHotelOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |  |
|**url** | **String** | The same page on Kayak. |  |



