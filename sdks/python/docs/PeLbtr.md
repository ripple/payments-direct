# PeLbtr

Rails: CCE (Cámara de Compensación Electrónica), LBTR (Sistema de Liquidación Bruta en Tiempo Real)  Rail Definitions:  CCE: - Availability: 24/7/365 - Limit: PEN 1 to PEN 30,000 - Settlement: Real-time - Cut-off time: None - Banking holidays: Not applicable  LBTR: - Availability: Business days only - Limit: Above PEN 30,000, no maximum - Settlement: Same-day or next business day - Cut-off time: 6:00 PM PET - Banking holidays: Peru banking holidays apply  Routing Evaluation Order: CCE > LBTR. The rail is selected from the payment amount. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | The name of the identity&#39;s bank | 
**bank_branch_city** | **str** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**bank_code** | **str** | The 3-digit domestic code of the identity&#39;s bank in Peru. See the corridor&#39;s Integration resources page for the supported codes. | 
**account_number** | **str** | The identity&#39;s bank account number. Exactly 20 digits. | 
**account_type** | **str** | The identity&#39;s account type, as the beneficiary&#39;s bank names it. Send &#x60;CHECKING&#x60; for a cuenta corriente, &#x60;SAVINGS&#x60; for a cuenta de ahorro, and &#x60;MAESTRA&#x60; for a cuenta maestra. | 

## Example

```python
from ripple_payments_direct.models.pe_lbtr import PeLbtr

# TODO update the JSON string below
json = "{}"
# create an instance of PeLbtr from a JSON string
pe_lbtr_instance = PeLbtr.from_json(json)
# print the JSON string representation of the object
print(PeLbtr.to_json())

# convert the object into a dict
pe_lbtr_dict = pe_lbtr_instance.to_dict()
# create an instance of PeLbtr from a dict
pe_lbtr_from_dict = PeLbtr.from_dict(pe_lbtr_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


