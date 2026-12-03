# CnBankPayout

Rails: CNAPS (bank account), CUP (China UnionPay card)  The payout partner selects the settlement rail at execution.  CNAPS: - Availability: Business days and banking hours only (HVPS); batch throughout day (BEPS) - Settlement: Same-day (HVPS real-time gross; BEPS batched) - Cut-off time: 16:00 CST (varies by bank) - Banking holidays: China banking holidays apply  CUP (China UnionPay): - Availability: 24/7/365 - Limit: Varies by bank and account type - Settlement: Real-time or near real-time - Cut-off time: None - Banking holidays: Not applicable 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankName** | **string** | Bank Name in English | [default to undefined]
**bankBranchCity** | **string** | The city of the identity\&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple\&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] [default to undefined]
**bankCode** | **string** | The bank code of the identity\&#39;s bank. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | [default to undefined]
**accountNumber** | **string** | Account Number | [default to undefined]
**accountHolderName** | **string** | Account Name in Hanzi | [default to undefined]

## Example

```typescript
import { CnBankPayout } from '@ripple/payments-direct-client';

const instance: CnBankPayout = {
    bankName,
    bankBranchCity,
    bankCode,
    accountNumber,
    accountHolderName,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
