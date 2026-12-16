# PeLbtr

Rails: CCE (Cámara de Compensación Electrónica), LBTR (Sistema de Liquidación Bruta en Tiempo Real)  Rail Definitions:  CCE: - Availability: 24/7/365 - Limit: PEN 1 to PEN 30,000 - Settlement: Real-time - Cut-off time: None - Banking holidays: Not applicable  LBTR: - Availability: Business days only - Limit: Above PEN 30,000, no maximum - Settlement: Same-day or next business day - Cut-off time: 6:00 PM PET - Banking holidays: Peru banking holidays apply  Routing Evaluation Order: CCE > LBTR. The rail is selected from the payment amount. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bankName** | **string** | The name of the identity\&#39;s bank | [default to undefined]
**bankBranchCity** | **string** | The city of the identity\&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple\&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] [default to undefined]
**bankCode** | **string** | The 3-digit domestic code of the identity\&#39;s bank in Peru. See the corridor\&#39;s Integration resources page for the supported codes. | [default to undefined]
**accountNumber** | **string** | The identity\&#39;s bank account number. Exactly 20 digits. | [default to undefined]
**accountType** | **string** | The identity\&#39;s account type, as the beneficiary\&#39;s bank names it. Send &#x60;CHECKING&#x60; for a cuenta corriente, &#x60;SAVINGS&#x60; for a cuenta de ahorro, and &#x60;MAESTRA&#x60; for a cuenta maestra. | [default to undefined]

## Example

```typescript
import { PeLbtr } from '@ripple/payments-direct-client';

const instance: PeLbtr = {
    bankName,
    bankBranchCity,
    bankCode,
    accountNumber,
    accountType,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
