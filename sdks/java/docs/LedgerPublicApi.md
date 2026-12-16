# LedgerPublicApi

All URIs are relative to *https://api.test.ripple.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getBalances**](LedgerPublicApi.md#getBalances) | **GET** /v2/balances | Get available balances |
| [**getStatementsTransactionsForCustomer**](LedgerPublicApi.md#getStatementsTransactionsForCustomer) | **GET** /v2/ledger-transactions | Get ledger transactions |



## getBalances

> GetBalances200ResponseDTO getBalances(currency)

Get available balances

### Example

```java
// Import classes:
import com.ripple.payments.direct.ApiClient;
import com.ripple.payments.direct.ApiException;
import com.ripple.payments.direct.Configuration;
import com.ripple.payments.direct.auth.*;
import com.ripple.payments.direct.models.*;
import com.ripple.payments.direct.api.LedgerPublicApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.test.ripple.com");
        
        // Configure HTTP bearer authorization: Bearer
        HttpBearerAuth Bearer = (HttpBearerAuth) defaultClient.getAuthentication("Bearer");
        Bearer.setBearerToken("BEARER TOKEN");

        LedgerPublicApi apiInstance = new LedgerPublicApi(defaultClient);
        String currency = "currency_example"; // String | The currency for which you want to get the balance.
        try {
            GetBalances200ResponseDTO result = apiInstance.getBalances(currency);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling LedgerPublicApi#getBalances");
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
| **currency** | **String**| The currency for which you want to get the balance. | [optional] |

### Return type

[**GetBalances200ResponseDTO**](GetBalances200ResponseDTO.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Successful response containing balance details. |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized access |  -  |
| **500** | Internal server error |  -  |


## getStatementsTransactionsForCustomer

> GetStatementsTransactionsForCustomer200ResponseDTO getStatementsTransactionsForCustomer(currency, startDttm, endDttm, pageSize, status, txnReference, offset, sortKey, sortDirection, fundingType)

Get ledger transactions

Retrieve a paginated list of ledger transactions within a specified date and time range. This endpoint returns detailed transaction data, including amounts, references, operations, and running balances.

### Example

```java
// Import classes:
import com.ripple.payments.direct.ApiClient;
import com.ripple.payments.direct.ApiException;
import com.ripple.payments.direct.Configuration;
import com.ripple.payments.direct.auth.*;
import com.ripple.payments.direct.models.*;
import com.ripple.payments.direct.api.LedgerPublicApi;

public class Example {
    public static void main(String[] args) {
        ApiClient defaultClient = Configuration.getDefaultApiClient();
        defaultClient.setBasePath("https://api.test.ripple.com");
        
        // Configure HTTP bearer authorization: Bearer
        HttpBearerAuth Bearer = (HttpBearerAuth) defaultClient.getAuthentication("Bearer");
        Bearer.setBearerToken("BEARER TOKEN");

        LedgerPublicApi apiInstance = new LedgerPublicApi(defaultClient);
        String currency = "USD"; // String | Three-letter ISO 4217 currency code for the transactions to return (for example, USD).
        OffsetDateTime startDttm = OffsetDateTime.parse("2022-02-27T08:30:00Z"); // OffsetDateTime | Start of the date and time range (inclusive) for which you want to retrieve ledger transactions.  Send an ISO-8601 date and time with an offset, for example `2022-02-27T08:30:00Z`. Any offset is accepted and converted to UTC, so `2022-02-27T14:00:00+05:30` selects the same instant as `2022-02-27T08:30:00Z`. You do not need to convert to UTC yourself. Seconds may be omitted, as in `2022-02-27T08:30Z`. A date on its own, such as `2022-02-27`, is not accepted, because it states neither a time nor a time zone. 
        OffsetDateTime endDttm = OffsetDateTime.parse("2022-02-27T08:30:00Z"); // OffsetDateTime | End of the date and time range (exclusive) for which you want to retrieve ledger transactions.  Takes the same formats as `start-dttm`. Send an ISO-8601 date and time with an offset, with optional seconds, converted to UTC whatever offset you send. A date on its own is not accepted. 
        Integer pageSize = 56; // Integer | Number of records to return in the response page. Use page-size together with offset for offset-based pagination
        String status = "status_example"; // String | Filter results by transaction status. `SUCCESS` returns ledger transactions that completed successfully. `PENDING` is reserved for future use to represent an in-flight ledger transaction. 
        String txnReference = "txnReference_example"; // String | Filter results by an exact transaction reference. Use this to locate all ledger transactions associated with a specific external reference.
        Integer offset = 56; // Integer | Number of records to skip before starting to return results. Use this with page-size to implement offset-based pagination.  For example, `offset=25&page-size=25` returns the second page of results. 
        String sortKey = "sortKey_example"; // String | Sort the results by one of these fields.  - `CREATED_AT` sorts by transaction creation timestamp. - `STATEMENT_OPERATION` sorts by the operation type, for example CREDIT or DEBIT. - `STATEMENT_SOURCE` sorts by the transaction source, for example PAYMENTS or BANK. - `STATEMENT_STATUS` sorts by the ledger transaction status. - `STATEMENT_TXN_REFERENCE` sorts by the transaction reference. - `STATEMENT_UPDATED_AT` sorts by the last update timestamp. 
        String sortDirection = "sortDirection_example"; // String | Sort direction. `ASC` returns results in ascending order and `DESC` returns them in descending order. 
        String fundingType = "PRE_FUNDING"; // String | Filter results by funding type with one of these values. - `PRE_FUNDING` returns transactions of your pre-funded balance. - `CREDIT_FUNDING` returns transactions of your credit-funded payments.  If you omit it, you get either your PRE_FUNDING transactions or all your transactions in the currency, depending on how Ripple has set up your account. To get the transactions of one funding type, send this parameter. 
        try {
            GetStatementsTransactionsForCustomer200ResponseDTO result = apiInstance.getStatementsTransactionsForCustomer(currency, startDttm, endDttm, pageSize, status, txnReference, offset, sortKey, sortDirection, fundingType);
            System.out.println(result);
        } catch (ApiException e) {
            System.err.println("Exception when calling LedgerPublicApi#getStatementsTransactionsForCustomer");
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
| **currency** | **String**| Three-letter ISO 4217 currency code for the transactions to return (for example, USD). | |
| **startDttm** | **OffsetDateTime**| Start of the date and time range (inclusive) for which you want to retrieve ledger transactions.  Send an ISO-8601 date and time with an offset, for example &#x60;2022-02-27T08:30:00Z&#x60;. Any offset is accepted and converted to UTC, so &#x60;2022-02-27T14:00:00+05:30&#x60; selects the same instant as &#x60;2022-02-27T08:30:00Z&#x60;. You do not need to convert to UTC yourself. Seconds may be omitted, as in &#x60;2022-02-27T08:30Z&#x60;. A date on its own, such as &#x60;2022-02-27&#x60;, is not accepted, because it states neither a time nor a time zone.  | |
| **endDttm** | **OffsetDateTime**| End of the date and time range (exclusive) for which you want to retrieve ledger transactions.  Takes the same formats as &#x60;start-dttm&#x60;. Send an ISO-8601 date and time with an offset, with optional seconds, converted to UTC whatever offset you send. A date on its own is not accepted.  | |
| **pageSize** | **Integer**| Number of records to return in the response page. Use page-size together with offset for offset-based pagination | |
| **status** | **String**| Filter results by transaction status. &#x60;SUCCESS&#x60; returns ledger transactions that completed successfully. &#x60;PENDING&#x60; is reserved for future use to represent an in-flight ledger transaction.  | [optional] |
| **txnReference** | **String**| Filter results by an exact transaction reference. Use this to locate all ledger transactions associated with a specific external reference. | [optional] |
| **offset** | **Integer**| Number of records to skip before starting to return results. Use this with page-size to implement offset-based pagination.  For example, &#x60;offset&#x3D;25&amp;page-size&#x3D;25&#x60; returns the second page of results.  | [optional] |
| **sortKey** | **String**| Sort the results by one of these fields.  - &#x60;CREATED_AT&#x60; sorts by transaction creation timestamp. - &#x60;STATEMENT_OPERATION&#x60; sorts by the operation type, for example CREDIT or DEBIT. - &#x60;STATEMENT_SOURCE&#x60; sorts by the transaction source, for example PAYMENTS or BANK. - &#x60;STATEMENT_STATUS&#x60; sorts by the ledger transaction status. - &#x60;STATEMENT_TXN_REFERENCE&#x60; sorts by the transaction reference. - &#x60;STATEMENT_UPDATED_AT&#x60; sorts by the last update timestamp.  | [optional] |
| **sortDirection** | **String**| Sort direction. &#x60;ASC&#x60; returns results in ascending order and &#x60;DESC&#x60; returns them in descending order.  | [optional] |
| **fundingType** | **String**| Filter results by funding type with one of these values. - &#x60;PRE_FUNDING&#x60; returns transactions of your pre-funded balance. - &#x60;CREDIT_FUNDING&#x60; returns transactions of your credit-funded payments.  If you omit it, you get either your PRE_FUNDING transactions or all your transactions in the currency, depending on how Ripple has set up your account. To get the transactions of one funding type, send this parameter.  | [optional] [enum: PRE_FUNDING, CREDIT_FUNDING] |

### Return type

[**GetStatementsTransactionsForCustomer200ResponseDTO**](GetStatementsTransactionsForCustomer200ResponseDTO.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, text/csv


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | A page of ledger statement transactions for the customer that match the specified query parameters. |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **500** | Internal server error |  -  |

