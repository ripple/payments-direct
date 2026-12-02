# BusinessIdentityLocalizedHanzi

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BusinessName** | Pointer to **string** | Business legal name in Chinese Hanzi characters.  Not enforced when you create or update the identity. It is required at payment time for CNY payments to China when the purpose code is &#x60;GDDS&#x60; or &#x60;SCVE&#x60;. See the corridor&#39;s Integration resources page.  | [optional] 

## Methods

### NewBusinessIdentityLocalizedHanzi

`func NewBusinessIdentityLocalizedHanzi() *BusinessIdentityLocalizedHanzi`

NewBusinessIdentityLocalizedHanzi instantiates a new BusinessIdentityLocalizedHanzi object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBusinessIdentityLocalizedHanziWithDefaults

`func NewBusinessIdentityLocalizedHanziWithDefaults() *BusinessIdentityLocalizedHanzi`

NewBusinessIdentityLocalizedHanziWithDefaults instantiates a new BusinessIdentityLocalizedHanzi object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBusinessName

`func (o *BusinessIdentityLocalizedHanzi) GetBusinessName() string`

GetBusinessName returns the BusinessName field if non-nil, zero value otherwise.

### GetBusinessNameOk

`func (o *BusinessIdentityLocalizedHanzi) GetBusinessNameOk() (*string, bool)`

GetBusinessNameOk returns a tuple with the BusinessName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessName

`func (o *BusinessIdentityLocalizedHanzi) SetBusinessName(v string)`

SetBusinessName sets BusinessName field to given value.

### HasBusinessName

`func (o *BusinessIdentityLocalizedHanzi) HasBusinessName() bool`

HasBusinessName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


