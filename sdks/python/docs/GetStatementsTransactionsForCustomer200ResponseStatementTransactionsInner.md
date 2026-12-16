# GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tenant** | **str** | Identifier of the customer that owns this ledger transaction. | [optional] 
**amount** | **str** | Amount of the transaction applied to the customer&#39;s ledger account, represented as a decimal string. | [optional] 
**currency** | **str** | Three-letter ISO 4217 currency code of the transaction. | [optional] 
**txn_reference** | **str** | External reference that links this ledger transaction to a payment or other upstream operation.  | [optional] 
**operation** | **str** | Operation performed on the customer&#39;s prefunded ledger account. | [optional] 
**txn_source** | **str** | Source of the ledger transaction (for example, which system or flow created it). | [optional] 
**status** | **str** | State of the ledger transaction. | [optional] 
**created_dttm** | **datetime** | Timestamp (UTC) when the ledger transaction was created. | [optional] 
**updated_dttm** | **datetime** | Timestamp (UTC) when the ledger transaction was last updated. | [optional] 
**available_balance_before** | **str** | Available ledger account balance (in the transaction currency) immediately before this transaction was applied, represented as a decimal string. | [optional] 
**available_balance_after** | **str** | Available ledger account balance (in the transaction currency) immediately after this transaction was applied, represented as a decimal string. | [optional] 
**funding_type** | **str** | Funding type the transaction belongs to. Present when the transactions were selected by funding type, either because &#x60;fundingType&#x60; was sent or because the customer is funded by both pre-funding and post-funding (credit); absent otherwise.  | [optional] 

## Example

```python
from ripple_payments_direct.models.get_statements_transactions_for_customer200_response_statement_transactions_inner import GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner from a JSON string
get_statements_transactions_for_customer200_response_statement_transactions_inner_instance = GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner.from_json(json)
# print the JSON string representation of the object
print(GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner.to_json())

# convert the object into a dict
get_statements_transactions_for_customer200_response_statement_transactions_inner_dict = get_statements_transactions_for_customer200_response_statement_transactions_inner_instance.to_dict()
# create an instance of GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner from a dict
get_statements_transactions_for_customer200_response_statement_transactions_inner_from_dict = GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInner.from_dict(get_statements_transactions_for_customer200_response_statement_transactions_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


