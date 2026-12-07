

# HkBankPayoutDTO

Rails: Bank Payout  Rail Definitions:  Bank Payout: - Availability: Business days only - Limit: None - Settlement: Same-day to T+1 - Cut-off time: Bank-dependent - Banking holidays: Hong Kong banking holidays apply  Routing Evaluation Order: Not applicable 

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**bankName** | **String** | The name of the beneficiary&#39;s bank |  |
|**bankBranchCity** | **String** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  |  [optional] |
|**accountNumber** | **String** | Bank account number (BBAN) |  |
|**accountHolderName** | **String** | Name of the account holder |  |
|**swiftCode** | **String** | SWIFT/BIC code of the bank |  |
|**currency** | **String** | Currency code. Only HKD is supported for Hong Kong Bank Payout. |  [optional] |



