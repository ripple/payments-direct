# AuNpp

Rails: NPP (New Payments Platform), Direct Entry (DE/BECS)  Rail Definitions:  NPP: - Availability: 24/7/365 - Limit: Varies by payout route - Settlement: Real-time - Cut-off time: None - Banking holidays: Not applicable  Direct Entry (BECS): - Availability: Business days only - Limit: Varies by payout route - Settlement: Same-day or next business day - Cut-off time: Bank-dependent - Banking holidays: Not applicable  Rail Selection:   A payment cannot be directed to a rail from the request. NPP carries the   payment unless the beneficiary\'s bank cannot be reached over NPP, or the   beneficiary\'s account cannot accept the payment over NPP, in which case Direct   Entry carries it instead. Those are the only two cases, and the amount never   decides the rail. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankName** | **string** | The name of the identity\&#39;s bank | [default to undefined]
**bsbCode** | **string** | The 6-digit Bank-State-Branch (BSB) routing code | [default to undefined]
**accountNumber** | **string** | The identity\&#39;s bank account number | [default to undefined]

## Example

```typescript
import { AuNpp } from '@ripple/payments-direct-client';

const instance: AuNpp = {
    bankName,
    bsbCode,
    accountNumber,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
