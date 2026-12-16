# GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tenant** | **string** | Identifier of the customer that owns this ledger transaction. | [optional] [default to undefined]
**amount** | **string** | Amount of the transaction applied to the customer\&#39;s ledger account, represented as a decimal string. | [optional] [default to undefined]
**currency** | **string** | Three-letter ISO 4217 currency code of the transaction. | [optional] [default to undefined]
**txnReference** | **string** | External reference that links this ledger transaction to a payment or other upstream operation.  | [optional] [default to undefined]
**operation** | **string** | Operation performed on the customer\&#39;s prefunded ledger account. | [optional] [default to undefined]
**txnSource** | **string** | Source of the ledger transaction (for example, which system or flow created it). | [optional] [default to undefined]
**status** | **string** | State of the ledger transaction. | [optional] [default to undefined]
**createdDttm** | **string** | Timestamp (UTC) when the ledger transaction was created. | [optional] [default to undefined]
**updatedDttm** | **string** | Timestamp (UTC) when the ledger transaction was last updated. | [optional] [default to undefined]
**availableBalanceBefore** | **string** | Available ledger account balance (in the transaction currency) immediately before this transaction was applied, represented as a decimal string. | [optional] [default to undefined]
**availableBalanceAfter** | **string** | Available ledger account balance (in the transaction currency) immediately after this transaction was applied, represented as a decimal string. | [optional] [default to undefined]
**fundingType** | **string** | Funding type the transaction belongs to. Present when the transactions were selected by funding type, either because &#x60;fundingType&#x60; was sent or because the customer is funded by both pre-funding and post-funding (credit); absent otherwise.  | [optional] [default to undefined]

## Example

```typescript
import { GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner } from '@ripple/payments-direct-client';

const instance: GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner = {
    tenant,
    amount,
    currency,
    txnReference,
    operation,
    txnSource,
    status,
    createdDttm,
    updatedDttm,
    availableBalanceBefore,
    availableBalanceAfter,
    fundingType,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
