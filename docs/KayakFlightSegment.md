

# KayakFlightSegment

One flight without a stop.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**airline** | [**KayakAirline**](KayakAirline.md) |  |  |
|**flightNumber** | **String** |  |  |
|**operatedBy** | **String** |  |  |
|**departureAirport** | [**KayakAirport**](KayakAirport.md) |  |  |
|**arrivalAirport** | [**KayakAirport**](KayakAirport.md) |  |  |
|**departureTime** | **String** | Local time of the airport, without an offset. |  |
|**arrivalTime** | **String** | Local time of the airport, without an offset. |  |
|**durationMinutes** | **Long** |  |  |
|**aircraft** | **String** |  |  |
|**overnight** | **Boolean** |  |  |
|**layoverMinutes** | **Long** | The wait before the next segment, null on the last one. |  |



