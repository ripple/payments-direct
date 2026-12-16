# ClTef

Rails: TEF (Transferencia Electrónica de Fondos)  Rail Definitions:  TEF: - Availability: 24/7/365 up to CLP 7,000,000; business days only above that - Limit: No limit - Settlement: Real-time up to CLP 7,000,000; same-day or next business day above that - Cut-off time: 3:25 PM CLT, for amounts above CLP 7,000,000 - Banking holidays: Chile banking holidays apply to amounts above CLP 7,000,000  Routing Evaluation Order: Not applicable 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | The name of the identity&#39;s bank | 
**bank_branch_city** | **str** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**bank_code** | **str** | The 3-digit domestic code of the identity&#39;s bank or prepaid account issuer in Chile. See the corridor&#39;s Integration resources page for the supported codes. | 
**account_number** | **str** | The identity&#39;s bank account number | 
**account_type** | **str** | The identity&#39;s account type, as the beneficiary&#39;s bank names it. Send &#x60;CHECKING&#x60; for a cuenta corriente, &#x60;SAVINGS&#x60; for a cuenta de ahorro, &#x60;VISTA&#x60; for a cuenta vista (demand account), and &#x60;RUT&#x60; for a BancoEstado CuentaRUT. For a CuentaRUT, the account number is the holder&#39;s RUT without the check digit. | 

## Example

```python
from ripple_payments_direct.models.cl_tef import ClTef

# TODO update the JSON string below
json = "{}"
# create an instance of ClTef from a JSON string
cl_tef_instance = ClTef.from_json(json)
# print the JSON string representation of the object
print(ClTef.to_json())

# convert the object into a dict
cl_tef_dict = cl_tef_instance.to_dict()
# create an instance of ClTef from a dict
cl_tef_from_dict = ClTef.from_dict(cl_tef_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


