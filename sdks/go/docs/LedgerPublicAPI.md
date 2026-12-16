# \LedgerPublicAPI

All URIs are relative to *https://api.test.ripple.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetBalances**](LedgerPublicAPI.md#GetBalances) | **Get** /v2/balances | Get available balances
[**GetStatementsTransactionsForCustomer**](LedgerPublicAPI.md#GetStatementsTransactionsForCustomer) | **Get** /v2/ledger-transactions | Get ledger transactions



## GetBalances

> GetBalances200Response GetBalances(ctx).Currency(currency).Execute()

Get available balances

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/paymentsdirect"
)

func main() {
	currency := "currency_example" // string | The currency for which you want to get the balance. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LedgerPublicAPI.GetBalances(context.Background()).Currency(currency).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LedgerPublicAPI.GetBalances``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBalances`: GetBalances200Response
	fmt.Fprintf(os.Stdout, "Response from `LedgerPublicAPI.GetBalances`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBalancesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **currency** | **string** | The currency for which you want to get the balance. | 

### Return type

[**GetBalances200Response**](GetBalances200Response.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetStatementsTransactionsForCustomer

> GetStatementsTransactionsForCustomer200Response GetStatementsTransactionsForCustomer(ctx).Currency(currency).StartDttm(startDttm).EndDttm(endDttm).PageSize(pageSize).Status(status).TxnReference(txnReference).Offset(offset).SortKey(sortKey).SortDirection(sortDirection).FundingType(fundingType).Execute()

Get ledger transactions



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID/paymentsdirect"
)

func main() {
	currency := "USD" // string | Three-letter ISO 4217 currency code for the transactions to return (for example, USD).
	startDttm := time.Now() // time.Time | Start of the date and time range (inclusive) for which you want to retrieve ledger transactions.  Send an ISO-8601 date and time with an offset, for example `2022-02-27T08:30:00Z`. Any offset is accepted and converted to UTC, so `2022-02-27T14:00:00+05:30` selects the same instant as `2022-02-27T08:30:00Z`. You do not need to convert to UTC yourself. Seconds may be omitted, as in `2022-02-27T08:30Z`. A date on its own, such as `2022-02-27`, is not accepted, because it states neither a time nor a time zone. 
	endDttm := time.Now() // time.Time | End of the date and time range (exclusive) for which you want to retrieve ledger transactions.  Takes the same formats as `start-dttm`. Send an ISO-8601 date and time with an offset, with optional seconds, converted to UTC whatever offset you send. A date on its own is not accepted. 
	pageSize := int32(56) // int32 | Number of records to return in the response page. Use page-size together with offset for offset-based pagination
	status := "status_example" // string | Filter results by transaction status. `SUCCESS` returns ledger transactions that completed successfully. `PENDING` is reserved for future use to represent an in-flight ledger transaction.  (optional)
	txnReference := "txnReference_example" // string | Filter results by an exact transaction reference. Use this to locate all ledger transactions associated with a specific external reference. (optional)
	offset := int32(56) // int32 | Number of records to skip before starting to return results. Use this with page-size to implement offset-based pagination.  For example, `offset=25&page-size=25` returns the second page of results.  (optional)
	sortKey := "sortKey_example" // string | Sort the results by one of these fields.  - `CREATED_AT` sorts by transaction creation timestamp. - `STATEMENT_OPERATION` sorts by the operation type, for example CREDIT or DEBIT. - `STATEMENT_SOURCE` sorts by the transaction source, for example PAYMENTS or BANK. - `STATEMENT_STATUS` sorts by the ledger transaction status. - `STATEMENT_TXN_REFERENCE` sorts by the transaction reference. - `STATEMENT_UPDATED_AT` sorts by the last update timestamp.  (optional)
	sortDirection := "sortDirection_example" // string | Sort direction. `ASC` returns results in ascending order and `DESC` returns them in descending order.  (optional)
	fundingType := "fundingType_example" // string | Filter results by funding type with one of these values. - `PRE_FUNDING` returns transactions of your pre-funded balance. - `CREDIT_FUNDING` returns transactions of your credit-funded payments.  If you omit it, you get either your PRE_FUNDING transactions or all your transactions in the currency, depending on how Ripple has set up your account. To get the transactions of one funding type, send this parameter.  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LedgerPublicAPI.GetStatementsTransactionsForCustomer(context.Background()).Currency(currency).StartDttm(startDttm).EndDttm(endDttm).PageSize(pageSize).Status(status).TxnReference(txnReference).Offset(offset).SortKey(sortKey).SortDirection(sortDirection).FundingType(fundingType).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LedgerPublicAPI.GetStatementsTransactionsForCustomer``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetStatementsTransactionsForCustomer`: GetStatementsTransactionsForCustomer200Response
	fmt.Fprintf(os.Stdout, "Response from `LedgerPublicAPI.GetStatementsTransactionsForCustomer`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetStatementsTransactionsForCustomerRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **currency** | **string** | Three-letter ISO 4217 currency code for the transactions to return (for example, USD). | 
 **startDttm** | **time.Time** | Start of the date and time range (inclusive) for which you want to retrieve ledger transactions.  Send an ISO-8601 date and time with an offset, for example &#x60;2022-02-27T08:30:00Z&#x60;. Any offset is accepted and converted to UTC, so &#x60;2022-02-27T14:00:00+05:30&#x60; selects the same instant as &#x60;2022-02-27T08:30:00Z&#x60;. You do not need to convert to UTC yourself. Seconds may be omitted, as in &#x60;2022-02-27T08:30Z&#x60;. A date on its own, such as &#x60;2022-02-27&#x60;, is not accepted, because it states neither a time nor a time zone.  | 
 **endDttm** | **time.Time** | End of the date and time range (exclusive) for which you want to retrieve ledger transactions.  Takes the same formats as &#x60;start-dttm&#x60;. Send an ISO-8601 date and time with an offset, with optional seconds, converted to UTC whatever offset you send. A date on its own is not accepted.  | 
 **pageSize** | **int32** | Number of records to return in the response page. Use page-size together with offset for offset-based pagination | 
 **status** | **string** | Filter results by transaction status. &#x60;SUCCESS&#x60; returns ledger transactions that completed successfully. &#x60;PENDING&#x60; is reserved for future use to represent an in-flight ledger transaction.  | 
 **txnReference** | **string** | Filter results by an exact transaction reference. Use this to locate all ledger transactions associated with a specific external reference. | 
 **offset** | **int32** | Number of records to skip before starting to return results. Use this with page-size to implement offset-based pagination.  For example, &#x60;offset&#x3D;25&amp;page-size&#x3D;25&#x60; returns the second page of results.  | 
 **sortKey** | **string** | Sort the results by one of these fields.  - &#x60;CREATED_AT&#x60; sorts by transaction creation timestamp. - &#x60;STATEMENT_OPERATION&#x60; sorts by the operation type, for example CREDIT or DEBIT. - &#x60;STATEMENT_SOURCE&#x60; sorts by the transaction source, for example PAYMENTS or BANK. - &#x60;STATEMENT_STATUS&#x60; sorts by the ledger transaction status. - &#x60;STATEMENT_TXN_REFERENCE&#x60; sorts by the transaction reference. - &#x60;STATEMENT_UPDATED_AT&#x60; sorts by the last update timestamp.  | 
 **sortDirection** | **string** | Sort direction. &#x60;ASC&#x60; returns results in ascending order and &#x60;DESC&#x60; returns them in descending order.  | 
 **fundingType** | **string** | Filter results by funding type with one of these values. - &#x60;PRE_FUNDING&#x60; returns transactions of your pre-funded balance. - &#x60;CREDIT_FUNDING&#x60; returns transactions of your credit-funded payments.  If you omit it, you get either your PRE_FUNDING transactions or all your transactions in the currency, depending on how Ripple has set up your account. To get the transactions of one funding type, send this parameter.  | 

### Return type

[**GetStatementsTransactionsForCustomer200Response**](GetStatementsTransactionsForCustomer200Response.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json, text/csv

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

