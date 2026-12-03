# SgMeps

Rails: RTGS (Real-Time Gross Settlement via MEPS+)  Rail Definitions:  RTGS (MEPS+): - Availability: Business days and banking hours only - Limit: SGD 999,999,999.99 per transaction (minimum SGD 0.01) - Settlement: Real-time - Cut-off time: 16:30 SGT - Banking holidays: Singapore banking holidays apply  Routing Evaluation Order: Not applicable 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankName** | **string** | The name of the identity\&#39;s bank | [default to undefined]
**bankBranchCity** | **string** | The city of the identity\&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple\&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] [default to undefined]
**swiftCode** | **string** | SWIFT/BIC code of the identity\&#39;s bank. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | [default to undefined]
**accountNumber** | **string** | The identity\&#39;s bank account number | [default to undefined]
**accountHolderName** | **string** | Name of the account holder | [default to undefined]

## Example

```typescript
import { SgMeps } from '@ripple/payments-direct-client';

const instance: SgMeps = {
    bankName,
    bankBranchCity,
    swiftCode,
    accountNumber,
    accountHolderName,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
