# VnBankPayout

Rails: NAPAS, CITAD  Rail Definitions:  NAPAS: - Availability: 24/7 - Limit: VND 50,000 to VND 499,999,999 per transaction - Settlement: Real-time - Cut-off time: None - Banking holidays: Not applicable  CITAD: - Availability: Vietnam banking days - Limit: VND 50,000 to VND 499,999,999 per transaction - Settlement: Same business day before the cut-off, next business day after it - Cut-off time: 16:00 ICT - Banking holidays: Vietnam banking holidays apply  Routing Evaluation Order: Selected from the beneficiary\'s bank and account 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankName** | **string** | The name of the identity\&#39;s bank | [default to undefined]
**bankBranchCity** | **string** | The city of the identity\&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple\&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] [default to undefined]
**bankCode** | **string** | Legacy bank code or Ripple Bank Code (RBC) for the destination bank in Vietnam. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | [default to undefined]
**accountNumber** | **string** | The identity\&#39;s bank account number | [default to undefined]

## Example

```typescript
import { VnBankPayout } from '@ripple/payments-direct-client';

const instance: VnBankPayout = {
    bankName,
    bankBranchCity,
    bankCode,
    accountNumber,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
