# BusinessIdentityLocalizedHanzi

Localized identity fields in Chinese Hanzi characters (汉字).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**business_name** | **str** | Business legal name in Chinese Hanzi characters.  Not enforced when you create or update the identity. It is required at payment time for CNY payments to China when the purpose code is &#x60;GDDS&#x60; or &#x60;SCVE&#x60;. See the corridor&#39;s Integration resources page.  | [optional] 

## Example

```python
from ripple_payments_direct.models.business_identity_localized_hanzi import BusinessIdentityLocalizedHanzi

# TODO update the JSON string below
json = "{}"
# create an instance of BusinessIdentityLocalizedHanzi from a JSON string
business_identity_localized_hanzi_instance = BusinessIdentityLocalizedHanzi.from_json(json)
# print the JSON string representation of the object
print(BusinessIdentityLocalizedHanzi.to_json())

# convert the object into a dict
business_identity_localized_hanzi_dict = business_identity_localized_hanzi_instance.to_dict()
# create an instance of BusinessIdentityLocalizedHanzi from a dict
business_identity_localized_hanzi_from_dict = BusinessIdentityLocalizedHanzi.from_dict(business_identity_localized_hanzi_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


