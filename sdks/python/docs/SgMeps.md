# SgMeps

Rails: RTGS (Real-Time Gross Settlement via MEPS+)  Rail Definitions:  RTGS (MEPS+): - Availability: Business days and banking hours only - Limit: SGD 999,999,999.99 per transaction (minimum SGD 0.01) - Settlement: Real-time - Cut-off time: 16:30 SGT - Banking holidays: Singapore banking holidays apply  Routing Evaluation Order: Not applicable 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | The name of the identity&#39;s bank | 
**bank_branch_city** | **str** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**swift_code** | **str** | SWIFT/BIC code of the identity&#39;s bank. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | 
**account_number** | **str** | The identity&#39;s bank account number | 
**account_holder_name** | **str** | Name of the account holder | 

## Example

```python
from ripple_payments_direct.models.sg_meps import SgMeps

# TODO update the JSON string below
json = "{}"
# create an instance of SgMeps from a JSON string
sg_meps_instance = SgMeps.from_json(json)
# print the JSON string representation of the object
print(SgMeps.to_json())

# convert the object into a dict
sg_meps_dict = sg_meps_instance.to_dict()
# create an instance of SgMeps from a dict
sg_meps_from_dict = SgMeps.from_dict(sg_meps_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


