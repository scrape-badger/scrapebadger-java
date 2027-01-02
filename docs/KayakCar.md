

# KayakCar

One car of one rental company.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**name** | **String** |  |  |
|**propertyClass** | **String** |  |  |
|**classCode** | **String** |  |  |
|**sippCode** | **String** | The rental class as an ACRISS code. |  |
|**pricePerDay** | **Double** |  |  |
|**totalPrice** | **Double** |  |  |
|**currency** | **String** | The currency of every price, as ISO 4217. |  |
|**agency** | [**KayakNamedCode**](KayakNamedCode.md) |  |  |
|**seats** | **Long** |  |  |
|**bags** | **Long** |  |  |
|**doors** | **Long** |  |  |
|**transmission** | **String** |  |  |
|**airConditioning** | **Boolean** |  |  |
|**fuelType** | **String** |  |  |
|**imageUrl** | **String** |  |  |
|**pickUp** | [**KayakCarLocation**](KayakCarLocation.md) |  |  |
|**dropOff** | [**KayakCarLocation**](KayakCarLocation.md) |  |  |
|**offersCount** | **Long** | How many offers there are in all. |  |
|**offers** | [**List&lt;KayakCarOffer&gt;**](KayakCarOffer.md) | Where to book it, cheapest first, as many as &#x60;max_offers&#x60;. |  |



