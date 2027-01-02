# KayakApi

All URIs are relative to *https://scrapebadger.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**kayakExploreDestinations**](KayakApi.md#kayakExploreDestinations) | **GET** /v1/kayak/flights/explore | Explore destinations |
| [**kayakFindPlaces**](KayakApi.md#kayakFindPlaces) | **GET** /v1/kayak/places | Find places |
| [**kayakGetCarPriceCalendar**](KayakApi.md#kayakGetCarPriceCalendar) | **GET** /v1/kayak/cars/calendar | Get car price calendar |
| [**kayakGetFlightPriceCalendar**](KayakApi.md#kayakGetFlightPriceCalendar) | **GET** /v1/kayak/flights/calendar | Get flight price calendar |
| [**kayakGetHotel**](KayakApi.md#kayakGetHotel) | **GET** /v1/kayak/hotels/{hotel_id} | Get hotel |
| [**kayakGetHotelCalendar**](KayakApi.md#kayakGetHotelCalendar) | **GET** /v1/kayak/hotels/calendar | Get hotel calendar |
| [**kayakGetHotelRates**](KayakApi.md#kayakGetHotelRates) | **GET** /v1/kayak/hotels/{hotel_id}/rates | Get hotel rates |
| [**kayakGetHotelReviews**](KayakApi.md#kayakGetHotelReviews) | **GET** /v1/kayak/hotels/{hotel_id}/reviews | Get hotel reviews |
| [**kayakKayakScraperHealthCheck**](KayakApi.md#kayakKayakScraperHealthCheck) | **GET** /v1/kayak/health | Kayak scraper health check |
| [**kayakKayakScraperHealthCheckHead**](KayakApi.md#kayakKayakScraperHealthCheckHead) | **HEAD** /v1/kayak/health | Kayak scraper health check |
| [**kayakListMarkets**](KayakApi.md#kayakListMarkets) | **GET** /v1/kayak/markets | List markets |
| [**kayakSearchFlights**](KayakApi.md#kayakSearchFlights) | **GET** /v1/kayak/flights/search | Search flights |
| [**kayakSearchHotels**](KayakApi.md#kayakSearchHotels) | **GET** /v1/kayak/hotels/search | Search hotels |
| [**kayakSearchRentalCars**](KayakApi.md#kayakSearchRentalCars) | **GET** /v1/kayak/cars/search | Search rental cars |


<a id="kayakExploreDestinations"></a>
# **kayakExploreDestinations**
> KayakExplore kayakExploreDestinations(origin, departureDate, returnDate, minDays, maxDays, maxPrice, nonstop, limit, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Explore destinations

Everywhere one can fly from an airport and the lowest price Kayak knows for each place, cheapest first, with its dates, airline and stops. 5 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String origin = "origin_example"; // String | Airport or city code to leave from.
    LocalDate departureDate = LocalDate.now(); // LocalDate | First day of the period to travel in; with `return_date`. As YYYY-MM-DD, at most a year ahead.
    LocalDate returnDate = LocalDate.now(); // LocalDate | Last day of the period; with `departure_date`. As YYYY-MM-DD, at most a year ahead.
    Long minDays = 56L; // Long | Shortest trip, in days.
    Long maxDays = 56L; // Long | Longest trip, in days.
    Long maxPrice = 56L; // Long | Highest price, in the market's currency.
    Boolean nonstop = false; // Boolean | Only nonstop flights.
    Long limit = 100L; // Long | Destinations in the answer.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakExplore result = apiInstance.kayakExploreDestinations(origin, departureDate, returnDate, minDays, maxDays, maxPrice, nonstop, limit, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakExploreDestinations");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **origin** | **String**| Airport or city code to leave from. | |
| **departureDate** | **LocalDate**| First day of the period to travel in; with &#x60;return_date&#x60;. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **returnDate** | **LocalDate**| Last day of the period; with &#x60;departure_date&#x60;. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **minDays** | **Long**| Shortest trip, in days. | [optional] |
| **maxDays** | **Long**| Longest trip, in days. | [optional] |
| **maxPrice** | **Long**| Highest price, in the market&#39;s currency. | [optional] |
| **nonstop** | **Boolean**| Only nonstop flights. | [optional] [default to false] |
| **limit** | **Long**| Destinations in the answer. | [optional] [default to 100] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakExplore**](KayakExplore.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakFindPlaces"></a>
# **kayakFindPlaces**
> KayakPlaces kayakFindPlaces(query, type, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Find places

The airports, cities, regions, landmarks and hotels that match a text, with their codes: &#x60;airport_code&#x60; for flights, &#x60;place_id&#x60; for hotels and cars. 2 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String query = "query_example"; // String | A place's name or an airport code.
    String type = "any"; // String | Only airports, or only cities.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakPlaces result = apiInstance.kayakFindPlaces(query, type, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakFindPlaces");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **query** | **String**| A place&#39;s name or an airport code. | |
| **type** | **String**| Only airports, or only cities. | [optional] [default to any] [enum: any, airport, city] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakPlaces**](KayakPlaces.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakGetCarPriceCalendar"></a>
# **kayakGetCarPriceCalendar**
> KayakCalendar kayakGetCarPriceCalendar(location, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get car price calendar

What a rental car costs on each day of the coming year in a place, with a low, medium or high mark. 5 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String location = "location_example"; // String | An airport code, a `place_id` of `/v1/kayak/places` (airport or city), or a name.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakCalendar result = apiInstance.kayakGetCarPriceCalendar(location, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakGetCarPriceCalendar");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **location** | **String**| An airport code, a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; (airport or city), or a name. | |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakCalendar**](KayakCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakGetFlightPriceCalendar"></a>
# **kayakGetFlightPriceCalendar**
> KayakCalendar kayakGetFlightPriceCalendar(origin, destination, tripType, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get flight price calendar

What a route costs on each day of the coming year, as Kayak shows it in its date picker, with a low, medium or high mark. Use it to find the cheap days before a search. 5 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String origin = "origin_example"; // String | Airport or city code to leave from.
    String destination = "destination_example"; // String | Airport or city code to fly to.
    String tripType = "round_trip"; // String | Prices of a round trip or of one way.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakCalendar result = apiInstance.kayakGetFlightPriceCalendar(origin, destination, tripType, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakGetFlightPriceCalendar");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **origin** | **String**| Airport or city code to leave from. | |
| **destination** | **String**| Airport or city code to fly to. | |
| **tripType** | **String**| Prices of a round trip or of one way. | [optional] [default to round_trip] [enum: round_trip, one_way] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakCalendar**](KayakCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakGetHotel"></a>
# **kayakGetHotel**
> KayakHotelDetails kayakGetHotel(hotelId, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get hotel

One hotel: address, coordinates, stars, phone, check-in times, policies, all amenities, photos, and the landmarks, transport and airports around it. 5 credits.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    Long hotelId = 56L; // Long | The hotel's id, `hotel_id` of a hotel search, such as 25341.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakHotelDetails result = apiInstance.kayakGetHotel(hotelId, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakGetHotel");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **hotelId** | **Long**| The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. | |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelDetails**](KayakHotelDetails.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakGetHotelCalendar"></a>
# **kayakGetHotelCalendar**
> KayakHotelCalendar kayakGetHotelCalendar(destination, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get hotel calendar

Which days of the coming year are low, medium or high for hotels in a city, as Kayak rates them. Levels only, no prices, and only for the days Kayak has rated: usually 100 to 340 of them, depending on the city and the market. 5 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String destination = "destination_example"; // String | A city: a `place_id` of `/v1/kayak/places` such as `city:28501`, or a name such as `London`, for which the first match is taken. Kayak has no such calendar for a region, an airport or a landmark.
    String market = "us"; // String | The country site to ask, as a two-letter code: each has a calendar of its own. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakHotelCalendar result = apiInstance.kayakGetHotelCalendar(destination, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakGetHotelCalendar");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **destination** | **String**| A city: a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; such as &#x60;city:28501&#x60;, or a name such as &#x60;London&#x60;, for which the first match is taken. Kayak has no such calendar for a region, an airport or a landmark. | |
| **market** | **String**| The country site to ask, as a two-letter code: each has a calendar of its own. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelCalendar**](KayakHotelCalendar.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakGetHotelRates"></a>
# **kayakGetHotelRates**
> KayakHotelRates kayakGetHotelRates(hotelId, checkIn, checkOut, adults, rooms, childrenAges, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get hotel rates

Every rate Kayak has for one hotel and one stay, by provider and room, cheapest first. &#x60;sign_in_required&#x60; marks prices that Kayak shows to its members only. 5 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    Long hotelId = 56L; // Long | The hotel's id, `hotel_id` of a hotel search, such as 25341.
    LocalDate checkIn = LocalDate.now(); // LocalDate | First night. As YYYY-MM-DD, at most a year ahead.
    LocalDate checkOut = LocalDate.now(); // LocalDate | Day of departure. As YYYY-MM-DD, at most a year ahead.
    Long adults = 2L; // Long | Adults in all rooms.
    Long rooms = 1L; // Long | Rooms.
    String childrenAges = "childrenAges_example"; // String | Ages of the children, separated by commas, such as `4,9`.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakHotelRates result = apiInstance.kayakGetHotelRates(hotelId, checkIn, checkOut, adults, rooms, childrenAges, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakGetHotelRates");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **hotelId** | **Long**| The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. | |
| **checkIn** | **LocalDate**| First night. As YYYY-MM-DD, at most a year ahead. | |
| **checkOut** | **LocalDate**| Day of departure. As YYYY-MM-DD, at most a year ahead. | |
| **adults** | **Long**| Adults in all rooms. | [optional] [default to 2] |
| **rooms** | **Long**| Rooms. | [optional] [default to 1] |
| **childrenAges** | **String**| Ages of the children, separated by commas, such as &#x60;4,9&#x60;. | [optional] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelRates**](KayakHotelRates.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakGetHotelReviews"></a>
# **kayakGetHotelReviews**
> KayakHotelReviews kayakGetHotelReviews(hotelId, travelerType, minScore, maxScore, months, query, page, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Get hotel reviews

Guest reviews of a hotel from several sites, 10 a page, with the text, score and source. The first page also has what the reviews say together: pros, cons, topics and who travels there. 5 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    Long hotelId = 56L; // Long | The hotel's id, `hotel_id` of a hotel search, such as 25341.
    String travelerType = "couples"; // String | Only reviews by these travelers.
    Long minScore = 0L; // Long | Lowest score out of 10.
    Long maxScore = 10L; // Long | Highest score out of 10.
    String months = "months_example"; // String | Only stays in these months, as numbers separated by commas: `6,7,8`.
    String query = "query_example"; // String | Only reviews with this text.
    Long page = 1L; // Long | The page, from 1.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakHotelReviews result = apiInstance.kayakGetHotelReviews(hotelId, travelerType, minScore, maxScore, months, query, page, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakGetHotelReviews");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **hotelId** | **Long**| The hotel&#39;s id, &#x60;hotel_id&#x60; of a hotel search, such as 25341. | |
| **travelerType** | **String**| Only reviews by these travelers. | [optional] [enum: couples, families, friends, solo, business] |
| **minScore** | **Long**| Lowest score out of 10. | [optional] [default to 0] |
| **maxScore** | **Long**| Highest score out of 10. | [optional] [default to 10] |
| **months** | **String**| Only stays in these months, as numbers separated by commas: &#x60;6,7,8&#x60;. | [optional] |
| **query** | **String**| Only reviews with this text. | [optional] |
| **page** | **Long**| The page, from 1. | [optional] [default to 1] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelReviews**](KayakHotelReviews.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakKayakScraperHealthCheck"></a>
# **kayakKayakScraperHealthCheck**
> Object kayakKayakScraperHealthCheck()

Kayak scraper health check

Check health of the Kayak scraper service (accepts HEAD).

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    try {
      Object result = apiInstance.kayakKayakScraperHealthCheck();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakKayakScraperHealthCheck");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**Object**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |

<a id="kayakKayakScraperHealthCheckHead"></a>
# **kayakKayakScraperHealthCheckHead**
> Object kayakKayakScraperHealthCheckHead()

Kayak scraper health check

Check health of the Kayak scraper service (accepts HEAD).

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    try {
      Object result = apiInstance.kayakKayakScraperHealthCheckHead();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakKayakScraperHealthCheckHead");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**Object**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |

<a id="kayakListMarkets"></a>
# **kayakListMarkets**
> KayakMarkets kayakListMarkets(prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

List markets

The 59 country sites of Kayak that the &#x60;market&#x60; parameter takes, with their currency and language. 1 credit.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakMarkets result = apiInstance.kayakListMarkets(prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakListMarkets");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakMarkets**](KayakMarkets.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakSearchFlights"></a>
# **kayakSearchFlights**
> KayakFlightSearch kayakSearchFlights(origin, destination, departureDate, returnDate, legs, flexibleDates, nearbyOriginAirports, nearbyDestinationAirports, cabinClass, adults, childrenAges, infantsOnLap, sort, stops, airlines, excludeAirlines, alliance, providers, minPrice, maxPrice, maxDurationMinutes, carryOnIncluded, checkedBagIncluded, page, limit, maxOffers, maxWait, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search flights

Flights for one way, a round trip or up to six legs, with every offer Kayak found: airline and agency prices, bags, change and cancellation terms, and the link to book. The answer also has the price trend, the cheapest, quickest and best price, and the filter values of the whole search. 10 credits; empty results free.  Give &#x60;origin&#x60;, &#x60;destination&#x60; and &#x60;departure_date&#x60; (and &#x60;return_date&#x60;), or &#x60;legs&#x60; for a multi-city trip. Airport and city codes both work: &#x60;/v1/kayak/places&#x60; finds them.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String origin = "origin_example"; // String | Airport or city code to leave from, such as JFK or NYC. Required without `legs`.
    String destination = "destination_example"; // String | Airport or city code to fly to. Required without `legs`.
    LocalDate departureDate = LocalDate.now(); // LocalDate | Day of the first flight. Required without `legs`. As YYYY-MM-DD, at most a year ahead.
    LocalDate returnDate = LocalDate.now(); // LocalDate | Day of the flight back; leave it out for one way. As YYYY-MM-DD, at most a year ahead.
    String legs = "legs_example"; // String | A multi-city trip of 2 to 6 flights instead of the four parameters above: `NYC-LON:2027-03-10,LON-PAR:2027-03-15`.
    String flexibleDates = "exact"; // String | Also search the days around.
    Boolean nearbyOriginAirports = false; // Boolean | Also search airports near the origin.
    Boolean nearbyDestinationAirports = false; // Boolean | Also search airports near the destination.
    String cabinClass = "economy"; // String | Cabin.
    Long adults = 1L; // Long | Travelers of 18 or older. At most 9 travelers in all.
    String childrenAges = "childrenAges_example"; // String | Ages (0 to 17) of the children with a seat of their own, separated by commas, such as `4,9`.
    Long infantsOnLap = 0L; // Long | Infants under 2 without a seat, at most one for each adult.
    String sort = "best"; // String | Order of the results.
    String stops = "any"; // String | Most stops in each direction.
    String airlines = "airlines_example"; // String | Only these airlines, as IATA codes separated by commas: `BA,AA`.
    String excludeAirlines = "excludeAirlines_example"; // String | Not these airlines: `FR,U2`. Not together with `airlines`.
    String alliance = "oneworld"; // String | Only airlines of this alliance.
    String providers = "providers_example"; // String | Only offers of these providers: ids from `filters.providers`, separated by commas.
    Long minPrice = 56L; // Long | Lowest price, in the market's currency.
    Long maxPrice = 56L; // Long | Highest price, in the market's currency.
    Long maxDurationMinutes = 56L; // Long | Longest flight time of a direction, in minutes.
    Boolean carryOnIncluded = false; // Boolean | Only fares with a carry-on bag.
    Boolean checkedBagIncluded = false; // Boolean | Only fares with a checked bag.
    Long page = 1L; // Long | The page, from 1.
    Long limit = 20L; // Long | Results on a page.
    Long maxOffers = 5L; // Long | How many offers to list for each result.
    Long maxWait = 30L; // Long | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakFlightSearch result = apiInstance.kayakSearchFlights(origin, destination, departureDate, returnDate, legs, flexibleDates, nearbyOriginAirports, nearbyDestinationAirports, cabinClass, adults, childrenAges, infantsOnLap, sort, stops, airlines, excludeAirlines, alliance, providers, minPrice, maxPrice, maxDurationMinutes, carryOnIncluded, checkedBagIncluded, page, limit, maxOffers, maxWait, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakSearchFlights");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **origin** | **String**| Airport or city code to leave from, such as JFK or NYC. Required without &#x60;legs&#x60;. | [optional] |
| **destination** | **String**| Airport or city code to fly to. Required without &#x60;legs&#x60;. | [optional] |
| **departureDate** | **LocalDate**| Day of the first flight. Required without &#x60;legs&#x60;. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **returnDate** | **LocalDate**| Day of the flight back; leave it out for one way. As YYYY-MM-DD, at most a year ahead. | [optional] |
| **legs** | **String**| A multi-city trip of 2 to 6 flights instead of the four parameters above: &#x60;NYC-LON:2027-03-10,LON-PAR:2027-03-15&#x60;. | [optional] |
| **flexibleDates** | **String**| Also search the days around. | [optional] [default to exact] [enum: exact, plus_1, minus_1, plus_minus_1, plus_minus_2, plus_minus_3] |
| **nearbyOriginAirports** | **Boolean**| Also search airports near the origin. | [optional] [default to false] |
| **nearbyDestinationAirports** | **Boolean**| Also search airports near the destination. | [optional] [default to false] |
| **cabinClass** | **String**| Cabin. | [optional] [default to economy] [enum: economy, premium_economy, business, first] |
| **adults** | **Long**| Travelers of 18 or older. At most 9 travelers in all. | [optional] [default to 1] |
| **childrenAges** | **String**| Ages (0 to 17) of the children with a seat of their own, separated by commas, such as &#x60;4,9&#x60;. | [optional] |
| **infantsOnLap** | **Long**| Infants under 2 without a seat, at most one for each adult. | [optional] [default to 0] |
| **sort** | **String**| Order of the results. | [optional] [default to best] [enum: best, price, price_desc, duration, duration_desc, departure_time, departure_time_desc, arrival_time, arrival_time_desc, return_departure_time, return_arrival_time, emissions] |
| **stops** | **String**| Most stops in each direction. | [optional] [default to any] [enum: any, nonstop, max_1, max_2] |
| **airlines** | **String**| Only these airlines, as IATA codes separated by commas: &#x60;BA,AA&#x60;. | [optional] |
| **excludeAirlines** | **String**| Not these airlines: &#x60;FR,U2&#x60;. Not together with &#x60;airlines&#x60;. | [optional] |
| **alliance** | **String**| Only airlines of this alliance. | [optional] [enum: oneworld, skyteam, star_alliance] |
| **providers** | **String**| Only offers of these providers: ids from &#x60;filters.providers&#x60;, separated by commas. | [optional] |
| **minPrice** | **Long**| Lowest price, in the market&#39;s currency. | [optional] |
| **maxPrice** | **Long**| Highest price, in the market&#39;s currency. | [optional] |
| **maxDurationMinutes** | **Long**| Longest flight time of a direction, in minutes. | [optional] |
| **carryOnIncluded** | **Boolean**| Only fares with a carry-on bag. | [optional] [default to false] |
| **checkedBagIncluded** | **Boolean**| Only fares with a checked bag. | [optional] [default to false] |
| **page** | **Long**| The page, from 1. | [optional] [default to 1] |
| **limit** | **Long**| Results on a page. | [optional] [default to 20] |
| **maxOffers** | **Long**| How many offers to list for each result. | [optional] [default to 5] |
| **maxWait** | **Long**| Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [optional] [default to 30] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakFlightSearch**](KayakFlightSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakSearchHotels"></a>
# **kayakSearchHotels**
> KayakHotelSearch kayakSearchHotels(destination, checkIn, checkOut, adults, rooms, childrenAges, sort, minStars, minRating, minPrice, maxPrice, freeCancellation, freeBreakfast, freeParking, payLater, amenities, propertyTypes, neighborhoods, providers, page, maxOffers, maxWait, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search hotels

Hotels, apartments and hostels in a city, region or country, or near an airport or landmark, for a stay: prices at every provider, guest score, photos, amenities and the filter values of the whole search. About 25 hotels a page. 10 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String destination = "destination_example"; // String | Where: a `place_id` of `/v1/kayak/places` such as `city:28501`, an airport code, or a name such as `London`, for which the first match is taken.
    LocalDate checkIn = LocalDate.now(); // LocalDate | First night. As YYYY-MM-DD, at most a year ahead.
    LocalDate checkOut = LocalDate.now(); // LocalDate | Day of departure. As YYYY-MM-DD, at most a year ahead.
    Long adults = 2L; // Long | Adults in all rooms.
    Long rooms = 1L; // Long | Rooms.
    String childrenAges = "childrenAges_example"; // String | Ages of the children, separated by commas, such as `4,9`.
    String sort = "recommended"; // String | Order of the results.
    Long minStars = 56L; // Long | Fewest stars.
    Long minRating = 56L; // Long | Lowest guest score out of 10.
    Long minPrice = 56L; // Long | Lowest price, in the market's currency.
    Long maxPrice = 56L; // Long | Highest price, in the market's currency.
    Boolean freeCancellation = false; // Boolean | Only offers with free cancellation.
    Boolean freeBreakfast = false; // Boolean | Only offers with breakfast.
    Boolean freeParking = false; // Boolean | Only hotels with free parking.
    Boolean payLater = false; // Boolean | Only offers paid at the hotel.
    String amenities = "amenities_example"; // String | Only hotels with these amenities: ids from `filters.amenities`, separated by commas, such as `wifi,pool`.
    String propertyTypes = "propertyTypes_example"; // String | Only these types: ids from `filters.property_types`, such as `hotel,hostel`.
    String neighborhoods = "neighborhoods_example"; // String | Only these neighborhoods: ids from `filters.neighborhoods`.
    String providers = "providers_example"; // String | Only offers of these providers: ids from `filters.providers`.
    Long page = 1L; // Long | The page, from 1.
    Long maxOffers = 5L; // Long | How many offers to list for each result.
    Long maxWait = 30L; // Long | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakHotelSearch result = apiInstance.kayakSearchHotels(destination, checkIn, checkOut, adults, rooms, childrenAges, sort, minStars, minRating, minPrice, maxPrice, freeCancellation, freeBreakfast, freeParking, payLater, amenities, propertyTypes, neighborhoods, providers, page, maxOffers, maxWait, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakSearchHotels");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **destination** | **String**| Where: a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; such as &#x60;city:28501&#x60;, an airport code, or a name such as &#x60;London&#x60;, for which the first match is taken. | |
| **checkIn** | **LocalDate**| First night. As YYYY-MM-DD, at most a year ahead. | |
| **checkOut** | **LocalDate**| Day of departure. As YYYY-MM-DD, at most a year ahead. | |
| **adults** | **Long**| Adults in all rooms. | [optional] [default to 2] |
| **rooms** | **Long**| Rooms. | [optional] [default to 1] |
| **childrenAges** | **String**| Ages of the children, separated by commas, such as &#x60;4,9&#x60;. | [optional] |
| **sort** | **String**| Order of the results. | [optional] [default to recommended] [enum: recommended, price, price_desc, rating, stars, distance] |
| **minStars** | **Long**| Fewest stars. | [optional] |
| **minRating** | **Long**| Lowest guest score out of 10. | [optional] |
| **minPrice** | **Long**| Lowest price, in the market&#39;s currency. | [optional] |
| **maxPrice** | **Long**| Highest price, in the market&#39;s currency. | [optional] |
| **freeCancellation** | **Boolean**| Only offers with free cancellation. | [optional] [default to false] |
| **freeBreakfast** | **Boolean**| Only offers with breakfast. | [optional] [default to false] |
| **freeParking** | **Boolean**| Only hotels with free parking. | [optional] [default to false] |
| **payLater** | **Boolean**| Only offers paid at the hotel. | [optional] [default to false] |
| **amenities** | **String**| Only hotels with these amenities: ids from &#x60;filters.amenities&#x60;, separated by commas, such as &#x60;wifi,pool&#x60;. | [optional] |
| **propertyTypes** | **String**| Only these types: ids from &#x60;filters.property_types&#x60;, such as &#x60;hotel,hostel&#x60;. | [optional] |
| **neighborhoods** | **String**| Only these neighborhoods: ids from &#x60;filters.neighborhoods&#x60;. | [optional] |
| **providers** | **String**| Only offers of these providers: ids from &#x60;filters.providers&#x60;. | [optional] |
| **page** | **Long**| The page, from 1. | [optional] [default to 1] |
| **maxOffers** | **Long**| How many offers to list for each result. | [optional] [default to 5] |
| **maxWait** | **Long**| Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [optional] [default to 30] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakHotelSearch**](KayakHotelSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

<a id="kayakSearchRentalCars"></a>
# **kayakSearchRentalCars**
> KayakCarSearch kayakSearchRentalCars(pickUpLocation, pickUpDate, dropOffDate, dropOffLocation, pickUpTime, dropOffTime, driverAge, sort, carClasses, agencies, transmission, fuelTypes, paymentTypes, providers, freeCancellation, minPrice, maxPrice, page, limit, maxOffers, maxWait, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2)

Search rental cars

Rental cars at an airport or in a city, with the price at every provider, the rental company, seats, bags, transmission, fuel policy, mileage and deposit, and the filter values of the whole search. 10 credits; empty results free.

### Example
```java
// Import classes:
import com.scrapebadger.client.ApiClient;
import com.scrapebadger.client.ApiException;
import com.scrapebadger.client.Configuration;
import com.scrapebadger.client.auth.*;
import com.scrapebadger.client.models.*;
import com.scrapebadger.client.api.KayakApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://scrapebadger.com");
    
    // Configure API key authorization: ApiKeyAuth
    ApiKeyAuth ApiKeyAuth = (ApiKeyAuth) defaultClient.getAuthentication("ApiKeyAuth");
    ApiKeyAuth.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKeyAuth.setApiKeyPrefix("Token");

    KayakApi apiInstance = new KayakApi(defaultClient);
    String pickUpLocation = "pickUpLocation_example"; // String | Where to pick the car up: an airport code such as LAX, a `place_id` of `/v1/kayak/places` (airport or city), or a name.
    LocalDate pickUpDate = LocalDate.now(); // LocalDate | Day of the pick-up. As YYYY-MM-DD, at most a year ahead.
    LocalDate dropOffDate = LocalDate.now(); // LocalDate | Day of the return. As YYYY-MM-DD, at most a year ahead.
    String dropOffLocation = "dropOffLocation_example"; // String | Where to return it, when elsewhere.
    String pickUpTime = "12:00"; // String | Local time, on the hour or half hour.
    String dropOffTime = "12:00"; // String | Local time, on the hour or half hour.
    Long driverAge = 56L; // Long | The driver's age: young and old drivers pay more.
    String sort = "recommended"; // String | Order of the results.
    String carClasses = "carClasses_example"; // String | Only these classes: ids from `filters.classes`, separated by commas, such as `small,suv`.
    String agencies = "agencies_example"; // String | Only these rental companies: ids from `filters.agencies`, such as `avis,hertz`.
    String transmission = "automatic"; // String | Only this transmission.
    String fuelTypes = "fuelTypes_example"; // String | Only these: ids from `filters.fuel_types`, such as `Hybrid,Electric`.
    String paymentTypes = "paymentTypes_example"; // String | Only these: ids from `filters.payment_types`, such as `POSTPAY`.
    String providers = "providers_example"; // String | Only offers of these providers: ids from `filters.providers`.
    Boolean freeCancellation = false; // Boolean | Only offers with free cancellation.
    Long minPrice = 56L; // Long | Lowest price, in the market's currency.
    Long maxPrice = 56L; // Long | Highest price, in the market's currency.
    Long page = 1L; // Long | The page, from 1.
    Long limit = 15L; // Long | Results on a page.
    Long maxOffers = 5L; // Long | How many offers to list for each result.
    Long maxWait = 30L; // Long | Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with `complete: false`.
    String market = "us"; // String | The country site to ask, as a two-letter code: it sets the currency and the language. All of them: `/v1/kayak/markets`.
    String prefer = "respond-async, wait=25"; // String | `respond-async[, wait=N]` (RFC 7240): run the call async. If it has not finished after `wait` seconds (0-120, default 25) the answer is `202` with a `request_id`; poll `GET /v1/requests/{request_id}`. Its `wait=` wins over `async_wait`; without one, `async_wait` sets the wait.
    URI xCallbackURL = new URI(); // URI | An `https` URL that receives the signed `request.completed` webhook when the call finishes. Implies async: on its own (no `Prefer`, `async` or `async_wait`) the answer is an immediate `202`; with `Prefer: respond-async` or `async=true` the call still waits 25 s unless a wait is given. Wins over `callback_url`.
    String idempotencyKey = "idempotencyKey_example"; // String | 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call's current state (`Idempotent-Replayed: true`) without running or billing it again; on a different call it is `409 idempotency_key_reused`. Applies to async calls only; on a synchronous call it is ignored. Wins over `idempotency_key`.
    Boolean async = true; // Boolean | Query form of `Prefer: respond-async`: `true` or `1` (also `yes`, `on`; `false`, `0`, `no`, `off` leave the call synchronous). Waits 25 s unless `async_wait` is given. Not sent to the scraper.
    Long asyncWait = 56L; // Long | Seconds (0-120; values outside are clamped) to wait for the result before answering `202`. Implies async. Not sent to the scraper.
    URI callbackUrl = new URI(); // URI | Query form of `X-Callback-URL` (URL-encode it). Implies async; on its own the answer is an immediate `202` (wait 0). Not sent to the scraper.
    String idempotencyKey2 = "idempotencyKey_example"; // String | Query form of `Idempotency-Key`. Not sent to the scraper.
    try {
      KayakCarSearch result = apiInstance.kayakSearchRentalCars(pickUpLocation, pickUpDate, dropOffDate, dropOffLocation, pickUpTime, dropOffTime, driverAge, sort, carClasses, agencies, transmission, fuelTypes, paymentTypes, providers, freeCancellation, minPrice, maxPrice, page, limit, maxOffers, maxWait, market, prefer, xCallbackURL, idempotencyKey, async, asyncWait, callbackUrl, idempotencyKey2);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling KayakApi#kayakSearchRentalCars");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pickUpLocation** | **String**| Where to pick the car up: an airport code such as LAX, a &#x60;place_id&#x60; of &#x60;/v1/kayak/places&#x60; (airport or city), or a name. | |
| **pickUpDate** | **LocalDate**| Day of the pick-up. As YYYY-MM-DD, at most a year ahead. | |
| **dropOffDate** | **LocalDate**| Day of the return. As YYYY-MM-DD, at most a year ahead. | |
| **dropOffLocation** | **String**| Where to return it, when elsewhere. | [optional] |
| **pickUpTime** | **String**| Local time, on the hour or half hour. | [optional] [default to 12:00] |
| **dropOffTime** | **String**| Local time, on the hour or half hour. | [optional] [default to 12:00] |
| **driverAge** | **Long**| The driver&#39;s age: young and old drivers pay more. | [optional] |
| **sort** | **String**| Order of the results. | [optional] [default to recommended] [enum: recommended, price, distance, rating] |
| **carClasses** | **String**| Only these classes: ids from &#x60;filters.classes&#x60;, separated by commas, such as &#x60;small,suv&#x60;. | [optional] |
| **agencies** | **String**| Only these rental companies: ids from &#x60;filters.agencies&#x60;, such as &#x60;avis,hertz&#x60;. | [optional] |
| **transmission** | **String**| Only this transmission. | [optional] [enum: automatic, manual] |
| **fuelTypes** | **String**| Only these: ids from &#x60;filters.fuel_types&#x60;, such as &#x60;Hybrid,Electric&#x60;. | [optional] |
| **paymentTypes** | **String**| Only these: ids from &#x60;filters.payment_types&#x60;, such as &#x60;POSTPAY&#x60;. | [optional] |
| **providers** | **String**| Only offers of these providers: ids from &#x60;filters.providers&#x60;. | [optional] |
| **freeCancellation** | **Boolean**| Only offers with free cancellation. | [optional] [default to false] |
| **minPrice** | **Long**| Lowest price, in the market&#39;s currency. | [optional] |
| **maxPrice** | **Long**| Highest price, in the market&#39;s currency. | [optional] |
| **page** | **Long**| The page, from 1. | [optional] [default to 1] |
| **limit** | **Long**| Results on a page. | [optional] [default to 15] |
| **maxOffers** | **Long**| How many offers to list for each result. | [optional] [default to 5] |
| **maxWait** | **Long**| Seconds to wait for Kayak to finish the search. A search nobody made lately takes 15 to 45 s. When the time runs out the answer holds what was found until then, with &#x60;complete: false&#x60;. | [optional] [default to 30] |
| **market** | **String**| The country site to ask, as a two-letter code: it sets the currency and the language. All of them: &#x60;/v1/kayak/markets&#x60;. | [optional] [default to us] |
| **prefer** | **String**| &#x60;respond-async[, wait&#x3D;N]&#x60; (RFC 7240): run the call async. If it has not finished after &#x60;wait&#x60; seconds (0-120, default 25) the answer is &#x60;202&#x60; with a &#x60;request_id&#x60;; poll &#x60;GET /v1/requests/{request_id}&#x60;. Its &#x60;wait&#x3D;&#x60; wins over &#x60;async_wait&#x60;; without one, &#x60;async_wait&#x60; sets the wait. | [optional] |
| **xCallbackURL** | **URI**| An &#x60;https&#x60; URL that receives the signed &#x60;request.completed&#x60; webhook when the call finishes. Implies async: on its own (no &#x60;Prefer&#x60;, &#x60;async&#x60; or &#x60;async_wait&#x60;) the answer is an immediate &#x60;202&#x60;; with &#x60;Prefer: respond-async&#x60; or &#x60;async&#x3D;true&#x60; the call still waits 25 s unless a wait is given. Wins over &#x60;callback_url&#x60;. | [optional] |
| **idempotencyKey** | **String**| 1-200 visible ASCII characters, per account, kept as long as the result (about 15 minutes). The same key on the same call returns that call&#39;s current state (&#x60;Idempotent-Replayed: true&#x60;) without running or billing it again; on a different call it is &#x60;409 idempotency_key_reused&#x60;. Applies to async calls only; on a synchronous call it is ignored. Wins over &#x60;idempotency_key&#x60;. | [optional] |
| **async** | **Boolean**| Query form of &#x60;Prefer: respond-async&#x60;: &#x60;true&#x60; or &#x60;1&#x60; (also &#x60;yes&#x60;, &#x60;on&#x60;; &#x60;false&#x60;, &#x60;0&#x60;, &#x60;no&#x60;, &#x60;off&#x60; leave the call synchronous). Waits 25 s unless &#x60;async_wait&#x60; is given. Not sent to the scraper. | [optional] |
| **asyncWait** | **Long**| Seconds (0-120; values outside are clamped) to wait for the result before answering &#x60;202&#x60;. Implies async. Not sent to the scraper. | [optional] |
| **callbackUrl** | **URI**| Query form of &#x60;X-Callback-URL&#x60; (URL-encode it). Implies async; on its own the answer is an immediate &#x60;202&#x60; (wait 0). Not sent to the scraper. | [optional] |
| **idempotencyKey2** | **String**| Query form of &#x60;Idempotency-Key&#x60;. Not sent to the scraper. | [optional] |

### Return type

[**KayakCarSearch**](KayakCarSearch.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful Response |  -  |
| **422** | Validation Error |  -  |
| **202** | Accepted: the async call is still running (it outlived its wait, or a callback was given with no wait). Poll &#x60;next_action.url&#x60;. A repeat with the same &#x60;Idempotency-Key&#x60; answers what that poll answers, with &#x60;Idempotent-Replayed: true&#x60;. |  * Location - &#x60;/v1/requests/{request_id}&#x60;. <br>  * Retry-After - Seconds until the next poll. <br>  * Idempotent-Replayed - &#x60;true&#x60; when this answers an earlier call with the same key. <br>  |

