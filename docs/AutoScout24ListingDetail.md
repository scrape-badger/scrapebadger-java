

# AutoScout24ListingDetail

Full public listing with normalized values and native specifications.  Native objects preserve optional equipment, energy, history and commercial fields. Missing seller-entered values remain unknown, rather than false.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**title** | **String** |  |  |
|**url** | **String** |  |  |
|**description** | **String** |  |  [optional] |
|**descriptionHtml** | **String** |  |  [optional] |
|**status** | **String** |  |  [optional] |
|**currency** | **String** |  |  [optional] |
|**price** | **Double** |  |  [optional] |
|**priceFormatted** | **String** |  |  [optional] |
|**netPrice** | **Double** |  |  [optional] |
|**vatRate** | **Double** |  |  [optional] |
|**isVatDeductible** | **Boolean** |  |  [optional] |
|**isNegotiable** | **Boolean** |  |  [optional] |
|**isPriceOnRequest** | **Boolean** |  |  [optional] |
|**isFinalPrice** | **Boolean** |  |  [optional] |
|**medianPrice** | **Double** |  |  [optional] |
|**priceEvaluation** | **Long** |  |  [optional] |
|**priceDetails** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**prices** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**superDeal** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**make** | **String** |  |  [optional] |
|**model** | **String** |  |  [optional] |
|**variant** | **String** |  |  [optional] |
|**version** | **String** |  |  [optional] |
|**mileageKm** | **Long** |  |  [optional] |
|**firstRegistration** | **String** | Month precision, YYYY-MM; no invented day or timestamp. |  [optional] |
|**registrationYear** | **Long** |  |  [optional] |
|**registrationMonth** | **Long** |  |  [optional] |
|**powerKw** | **Double** |  |  [optional] |
|**powerHp** | **Double** |  |  [optional] |
|**displacementCc** | **Long** |  |  [optional] |
|**transmission** | **String** |  |  [optional] |
|**bodyType** | **String** |  |  [optional] |
|**fuel** | **String** |  |  [optional] |
|**fuelType** | **String** |  |  [optional] |
|**seats** | **Long** |  |  [optional] |
|**doors** | **Long** |  |  [optional] |
|**vehicle** | **Map&lt;String, Object&gt;** | Complete useful native specifications, including rawData, energy and history. |  [optional] |
|**equipment** | **Map&lt;String, List&lt;Object&gt;&gt;** |  |  [optional] |
|**images** | **List&lt;String&gt;** |  |  [optional] |
|**headerImage** | **String** |  |  [optional] |
|**imageAltText** | **String** |  |  [optional] |
|**isCoverImagePlaceholder** | **Boolean** |  |  [optional] |
|**coverImageAttractiveness** | **Double** |  |  [optional] |
|**youtubeLink** | **String** |  |  [optional] |
|**twinnerUrl** | **String** |  |  [optional] |
|**has360View** | **Boolean** |  |  [optional] |
|**threeSixty** | **Object** |  |  [optional] |
|**vehicleReport** | **Object** |  |  [optional] |
|**partnerIntegrations** | **List&lt;Map&lt;String, Object&gt;&gt;** |  |  [optional] |
|**seller** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**location** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**ratings** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**rating** | **Double** |  |  [optional] |
|**ratingCount** | **Long** |  |  [optional] |
|**recommendPercentage** | **Double** |  |  [optional] |
|**whatsappNumber** | **String** |  |  [optional] |
|**identifier** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**articleType** | **String** |  |  [optional] |
|**vehicleType** | **String** |  |  [optional] |
|**isNew** | **Boolean** |  |  [optional] |
|**isDeliverable** | **Boolean** |  |  [optional] |
|**availability** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**availableAt** | **String** |  |  [optional] |
|**availableUtc** | **Double** |  |  [optional] |
|**createdAt** | **String** |  |  [optional] |
|**createdUtc** | **Double** |  |  [optional] |
|**leasingDetails** | **Object** |  |  [optional] |
|**warranty** | **Object** |  |  [optional] |
|**hasWarranty** | **Boolean** |  |  [optional] |
|**financingFlags** | **Object** |  |  [optional] |
|**financingAndInsurance** | **Object** | Summary of the financing, insurance and leasing offers shown on the listing (no tracking links). |  [optional] |
|**onlinePurchase** | **Object** | Online-purchase (smyle) details; null for ordinary dealer listings. |  [optional] |
|**seals** | **List&lt;Object&gt;** |  |  [optional] |
|**specialConditions** | **List&lt;Object&gt;** |  |  [optional] |
|**searchResultType** | **String** |  |  [optional] |
|**adTier** | **String** |  |  [optional] |
|**appliedAdTier** | **String** |  |  [optional] |
|**hasPremiumListingTreatment** | **Boolean** |  |  [optional] |
|**isTrending** | **Boolean** |  |  [optional] |
|**isListingBoost** | **Boolean** |  |  [optional] |
|**statistics** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**interactionStatistics** | **Map&lt;String, Object&gt;** |  |  [optional] |



