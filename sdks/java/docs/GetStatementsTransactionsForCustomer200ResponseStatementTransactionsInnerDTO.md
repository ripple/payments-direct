

# GetStatementsTransactionsForCustomer200ResponseStatementTransactionsInnerDTO


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**tenant** | **String** | Identifier of the customer that owns this ledger transaction. |  [optional] |
|**amount** | **String** | Amount of the transaction applied to the customer&#39;s ledger account, represented as a decimal string. |  [optional] |
|**currency** | **String** | Three-letter ISO 4217 currency code of the transaction. |  [optional] |
|**txnReference** | **String** | External reference that links this ledger transaction to a payment or other upstream operation.  |  [optional] |
|**operation** | **String** | Operation performed on the customer&#39;s prefunded ledger account. |  [optional] |
|**txnSource** | **String** | Source of the ledger transaction (for example, which system or flow created it). |  [optional] |
|**status** | **String** | State of the ledger transaction. |  [optional] |
|**createdDttm** | **OffsetDateTime** | Timestamp (UTC) when the ledger transaction was created. |  [optional] |
|**updatedDttm** | **OffsetDateTime** | Timestamp (UTC) when the ledger transaction was last updated. |  [optional] |
|**availableBalanceBefore** | **String** | Available ledger account balance (in the transaction currency) immediately before this transaction was applied, represented as a decimal string. |  [optional] |
|**availableBalanceAfter** | **String** | Available ledger account balance (in the transaction currency) immediately after this transaction was applied, represented as a decimal string. |  [optional] |
|**fundingType** | **String** | Funding type the transaction belongs to. Present when the transactions were selected by funding type, either because &#x60;fundingType&#x60; was sent or because the customer is funded by both pre-funding and post-funding (credit); absent otherwise.  |  [optional] |



