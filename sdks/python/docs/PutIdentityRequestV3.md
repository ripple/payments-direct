# PutIdentityRequestV3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nick_name** | **str** | The new nickname for the identity | [optional] 
**validate_payout_rails** | **List[str]** | The payment rails to validate the identity against | [optional] 
**tags** | **List[str]** | Tags are used to categorize the identity.  | [optional] 
**internal_id** | **str** | Client-provided unique identifier for idempotency and deduplication. Required for ORIGINATOR identities; optional for BENEFICIARY identities. Must be unique across all active identities in your organization. Duplicate values will result in a 409 Conflict error.  This is your own reference key, not the originator&#39;s account number. Use &#x60;originatorAccountNumber&#x60; for that.  | [optional] 
**originator_account_number** | **str** | The originator&#39;s account number, or your customer identifier for the originator. Required for ORIGINATOR identities on payments to China (&#x60;CN_BANK_PAYOUT&#x60; for CNY, &#x60;CN_CFXPS&#x60; for USD) and to Hong Kong (&#x60;HK_BANK_PAYOUT&#x60;); optional elsewhere. Only sent to payout partners for ORIGINATOR identities.  Must be unique across all active identities in your organization, including BENEFICIARY identities. Duplicate values return a 409 Conflict error.  Corridor length and character limits apply to this value but are not enforced on this field. See the corridor&#39;s Integration resources page.  | [optional] 
**business** | [**BusinessIdentity**](BusinessIdentity.md) |  | [optional] 
**individual** | [**IndividualIdentity**](IndividualIdentity.md) |  | [optional] 

## Example

```python
from ripple_payments_direct.models.put_identity_request_v3 import PutIdentityRequestV3

# TODO update the JSON string below
json = "{}"
# create an instance of PutIdentityRequestV3 from a JSON string
put_identity_request_v3_instance = PutIdentityRequestV3.from_json(json)
# print the JSON string representation of the object
print(PutIdentityRequestV3.to_json())

# convert the object into a dict
put_identity_request_v3_dict = put_identity_request_v3_instance.to_dict()
# create an instance of PutIdentityRequestV3 from a dict
put_identity_request_v3_from_dict = PutIdentityRequestV3.from_dict(put_identity_request_v3_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


