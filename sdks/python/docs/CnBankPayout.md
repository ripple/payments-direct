# CnBankPayout

Rails: CNAPS (bank account), CUP (China UnionPay card)  The payout partner selects the settlement rail at execution.  CNAPS: - Availability: Business days and banking hours only (HVPS); batch throughout day (BEPS) - Settlement: Same-day (HVPS real-time gross; BEPS batched) - Cut-off time: 16:00 CST (varies by bank) - Banking holidays: China banking holidays apply  CUP (China UnionPay): - Availability: 24/7/365 - Limit: Varies by bank and account type - Settlement: Real-time or near real-time - Cut-off time: None - Banking holidays: Not applicable 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_name** | **str** | Bank Name in English | 
**bank_branch_city** | **str** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**bank_code** | **str** | The bank code of the identity&#39;s bank. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | 
**account_number** | **str** | Account Number | 
**account_holder_name** | **str** | Account Name in Hanzi | 

## Example

```python
from ripple_payments_direct.models.cn_bank_payout import CnBankPayout

# TODO update the JSON string below
json = "{}"
# create an instance of CnBankPayout from a JSON string
cn_bank_payout_instance = CnBankPayout.from_json(json)
# print the JSON string representation of the object
print(CnBankPayout.to_json())

# convert the object into a dict
cn_bank_payout_dict = cn_bank_payout_instance.to_dict()
# create an instance of CnBankPayout from a dict
cn_bank_payout_from_dict = CnBankPayout.from_dict(cn_bank_payout_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


