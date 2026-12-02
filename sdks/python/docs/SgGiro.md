# SgGiro

Rails: GIRO (Singapore Interbank GIRO)  Rail Definitions:  GIRO: - Availability: Business days only (Monday to Friday) - Limit: SGD 1,000,000 per transaction - Settlement: Next business day (if submitted before cut-off) or two business days - Cut-off time: 16:40 SGT - Banking holidays: Singapore banking holidays apply  Routing Evaluation Order: Not applicable 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | The name of the identity&#39;s bank | 
**bank_branch_city** | **str** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**bank_code** | **str** | The bank code of the identity&#39;s bank. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | 
**account_number** | **str** | The identity&#39;s bank account number | 

## Example

```python
from ripple_payments_direct.models.sg_giro import SgGiro

# TODO update the JSON string below
json = "{}"
# create an instance of SgGiro from a JSON string
sg_giro_instance = SgGiro.from_json(json)
# print the JSON string representation of the object
print(SgGiro.to_json())

# convert the object into a dict
sg_giro_dict = sg_giro_instance.to_dict()
# create an instance of SgGiro from a dict
sg_giro_from_dict = SgGiro.from_dict(sg_giro_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


