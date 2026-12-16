# LedgerPublicApi

All URIs are relative to *https://api.test.ripple.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getBalances**](#getbalances) | **GET** /v2/balances | Get available balances|
|[**getStatementsTransactionsForCustomer**](#getstatementstransactionsforcustomer) | **GET** /v2/ledger-transactions | Get ledger transactions|

# **getBalances**
> GetBalances200Response getBalances()


### Example

```typescript
import {
    LedgerPublicApi,
    Configuration
} from '@ripple/payments-direct-client';

const configuration = new Configuration();
const apiInstance = new LedgerPublicApi(configuration);

let currency: string; //The currency for which you want to get the balance. (optional) (default to undefined)

const { status, data } = await apiInstance.getBalances(
    currency
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **currency** | [**string**] | The currency for which you want to get the balance. | (optional) defaults to undefined|


### Return type

**GetBalances200Response**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful response containing balance details. |  -  |
|**400** | Bad request |  -  |
|**401** | Unauthorized access |  -  |
|**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getStatementsTransactionsForCustomer**
> GetStatementsTransactionsForCustomer200Response getStatementsTransactionsForCustomer()

Retrieve a paginated list of ledger transactions within a specified date and time range. This endpoint returns detailed transaction data, including amounts, references, operations, and running balances.

### Example

```typescript
import {
    LedgerPublicApi,
    Configuration
} from '@ripple/payments-direct-client';

const configuration = new Configuration();
const apiInstance = new LedgerPublicApi(configuration);

let currency: string; //Three-letter ISO 4217 currency code for the transactions to return (for example, USD). (default to undefined)
let startDttm: string; //Start of the date and time range (inclusive) for which you want to retrieve ledger transactions.  Send an ISO-8601 date and time with an offset, for example `2022-02-27T08:30:00Z`. Any offset is accepted and converted to UTC, so `2022-02-27T14:00:00+05:30` selects the same instant as `2022-02-27T08:30:00Z`. You do not need to convert to UTC yourself. Seconds may be omitted, as in `2022-02-27T08:30Z`. A date on its own, such as `2022-02-27`, is not accepted, because it states neither a time nor a time zone.  (default to undefined)
let endDttm: string; //End of the date and time range (exclusive) for which you want to retrieve ledger transactions.  Takes the same formats as `start-dttm`. Send an ISO-8601 date and time with an offset, with optional seconds, converted to UTC whatever offset you send. A date on its own is not accepted.  (default to undefined)
let pageSize: number; //Number of records to return in the response page. Use page-size together with offset for offset-based pagination (default to undefined)
let status: string; //Filter results by transaction status. `SUCCESS` returns ledger transactions that completed successfully. `PENDING` is reserved for future use to represent an in-flight ledger transaction.  (optional) (default to undefined)
let txnReference: string; //Filter results by an exact transaction reference. Use this to locate all ledger transactions associated with a specific external reference. (optional) (default to undefined)
let offset: number; //Number of records to skip before starting to return results. Use this with page-size to implement offset-based pagination.  For example, `offset=25&page-size=25` returns the second page of results.  (optional) (default to undefined)
let sortKey: string; //Sort the results by one of these fields.  - `CREATED_AT` sorts by transaction creation timestamp. - `STATEMENT_OPERATION` sorts by the operation type, for example CREDIT or DEBIT. - `STATEMENT_SOURCE` sorts by the transaction source, for example PAYMENTS or BANK. - `STATEMENT_STATUS` sorts by the ledger transaction status. - `STATEMENT_TXN_REFERENCE` sorts by the transaction reference. - `STATEMENT_UPDATED_AT` sorts by the last update timestamp.  (optional) (default to undefined)
let sortDirection: string; //Sort direction. `ASC` returns results in ascending order and `DESC` returns them in descending order.  (optional) (default to undefined)
let fundingType: 'PRE_FUNDING' | 'CREDIT_FUNDING'; //Filter results by funding type with one of these values. - `PRE_FUNDING` returns transactions of your pre-funded balance. - `CREDIT_FUNDING` returns transactions of your credit-funded payments.  If you omit it, you get either your PRE_FUNDING transactions or all your transactions in the currency, depending on how Ripple has set up your account. To get the transactions of one funding type, send this parameter.  (optional) (default to undefined)

const { status, data } = await apiInstance.getStatementsTransactionsForCustomer(
    currency,
    startDttm,
    endDttm,
    pageSize,
    status,
    txnReference,
    offset,
    sortKey,
    sortDirection,
    fundingType
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **currency** | [**string**] | Three-letter ISO 4217 currency code for the transactions to return (for example, USD). | defaults to undefined|
| **startDttm** | [**string**] | Start of the date and time range (inclusive) for which you want to retrieve ledger transactions.  Send an ISO-8601 date and time with an offset, for example &#x60;2022-02-27T08:30:00Z&#x60;. Any offset is accepted and converted to UTC, so &#x60;2022-02-27T14:00:00+05:30&#x60; selects the same instant as &#x60;2022-02-27T08:30:00Z&#x60;. You do not need to convert to UTC yourself. Seconds may be omitted, as in &#x60;2022-02-27T08:30Z&#x60;. A date on its own, such as &#x60;2022-02-27&#x60;, is not accepted, because it states neither a time nor a time zone.  | defaults to undefined|
| **endDttm** | [**string**] | End of the date and time range (exclusive) for which you want to retrieve ledger transactions.  Takes the same formats as &#x60;start-dttm&#x60;. Send an ISO-8601 date and time with an offset, with optional seconds, converted to UTC whatever offset you send. A date on its own is not accepted.  | defaults to undefined|
| **pageSize** | [**number**] | Number of records to return in the response page. Use page-size together with offset for offset-based pagination | defaults to undefined|
| **status** | [**string**] | Filter results by transaction status. &#x60;SUCCESS&#x60; returns ledger transactions that completed successfully. &#x60;PENDING&#x60; is reserved for future use to represent an in-flight ledger transaction.  | (optional) defaults to undefined|
| **txnReference** | [**string**] | Filter results by an exact transaction reference. Use this to locate all ledger transactions associated with a specific external reference. | (optional) defaults to undefined|
| **offset** | [**number**] | Number of records to skip before starting to return results. Use this with page-size to implement offset-based pagination.  For example, &#x60;offset&#x3D;25&amp;page-size&#x3D;25&#x60; returns the second page of results.  | (optional) defaults to undefined|
| **sortKey** | [**string**] | Sort the results by one of these fields.  - &#x60;CREATED_AT&#x60; sorts by transaction creation timestamp. - &#x60;STATEMENT_OPERATION&#x60; sorts by the operation type, for example CREDIT or DEBIT. - &#x60;STATEMENT_SOURCE&#x60; sorts by the transaction source, for example PAYMENTS or BANK. - &#x60;STATEMENT_STATUS&#x60; sorts by the ledger transaction status. - &#x60;STATEMENT_TXN_REFERENCE&#x60; sorts by the transaction reference. - &#x60;STATEMENT_UPDATED_AT&#x60; sorts by the last update timestamp.  | (optional) defaults to undefined|
| **sortDirection** | [**string**] | Sort direction. &#x60;ASC&#x60; returns results in ascending order and &#x60;DESC&#x60; returns them in descending order.  | (optional) defaults to undefined|
| **fundingType** | [**&#39;PRE_FUNDING&#39; | &#39;CREDIT_FUNDING&#39;**]**Array<&#39;PRE_FUNDING&#39; &#124; &#39;CREDIT_FUNDING&#39;>** | Filter results by funding type with one of these values. - &#x60;PRE_FUNDING&#x60; returns transactions of your pre-funded balance. - &#x60;CREDIT_FUNDING&#x60; returns transactions of your credit-funded payments.  If you omit it, you get either your PRE_FUNDING transactions or all your transactions in the currency, depending on how Ripple has set up your account. To get the transactions of one funding type, send this parameter.  | (optional) defaults to undefined|


### Return type

**GetStatementsTransactionsForCustomer200Response**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/csv


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | A page of ledger statement transactions for the customer that match the specified query parameters. |  -  |
|**400** | Bad request |  -  |
|**401** | Unauthorized |  -  |
|**403** | Forbidden |  -  |
|**500** | Internal server error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

