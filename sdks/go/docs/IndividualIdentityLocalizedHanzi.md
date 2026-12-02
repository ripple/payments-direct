# IndividualIdentityLocalizedHanzi

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FirstName** | Pointer to **string** | Individual given name in Chinese Hanzi characters. | [optional] 
**LastName** | Pointer to **string** | Individual family name in Chinese Hanzi characters. | [optional] 
**BusinessName** | Pointer to **string** | Business name associated with the individual in Chinese Hanzi characters, for trade payments.  Not enforced when you create or update the identity. It is required at payment time for CNY payments to China when the purpose code is &#x60;GDDS&#x60; or &#x60;SCVE&#x60;. See the corridor&#39;s Integration resources page.  | [optional] 

## Methods

### NewIndividualIdentityLocalizedHanzi

`func NewIndividualIdentityLocalizedHanzi() *IndividualIdentityLocalizedHanzi`

NewIndividualIdentityLocalizedHanzi instantiates a new IndividualIdentityLocalizedHanzi object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIndividualIdentityLocalizedHanziWithDefaults

`func NewIndividualIdentityLocalizedHanziWithDefaults() *IndividualIdentityLocalizedHanzi`

NewIndividualIdentityLocalizedHanziWithDefaults instantiates a new IndividualIdentityLocalizedHanzi object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFirstName

`func (o *IndividualIdentityLocalizedHanzi) GetFirstName() string`

GetFirstName returns the FirstName field if non-nil, zero value otherwise.

### GetFirstNameOk

`func (o *IndividualIdentityLocalizedHanzi) GetFirstNameOk() (*string, bool)`

GetFirstNameOk returns a tuple with the FirstName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstName

`func (o *IndividualIdentityLocalizedHanzi) SetFirstName(v string)`

SetFirstName sets FirstName field to given value.

### HasFirstName

`func (o *IndividualIdentityLocalizedHanzi) HasFirstName() bool`

HasFirstName returns a boolean if a field has been set.

### GetLastName

`func (o *IndividualIdentityLocalizedHanzi) GetLastName() string`

GetLastName returns the LastName field if non-nil, zero value otherwise.

### GetLastNameOk

`func (o *IndividualIdentityLocalizedHanzi) GetLastNameOk() (*string, bool)`

GetLastNameOk returns a tuple with the LastName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastName

`func (o *IndividualIdentityLocalizedHanzi) SetLastName(v string)`

SetLastName sets LastName field to given value.

### HasLastName

`func (o *IndividualIdentityLocalizedHanzi) HasLastName() bool`

HasLastName returns a boolean if a field has been set.

### GetBusinessName

`func (o *IndividualIdentityLocalizedHanzi) GetBusinessName() string`

GetBusinessName returns the BusinessName field if non-nil, zero value otherwise.

### GetBusinessNameOk

`func (o *IndividualIdentityLocalizedHanzi) GetBusinessNameOk() (*string, bool)`

GetBusinessNameOk returns a tuple with the BusinessName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBusinessName

`func (o *IndividualIdentityLocalizedHanzi) SetBusinessName(v string)`

SetBusinessName sets BusinessName field to given value.

### HasBusinessName

`func (o *IndividualIdentityLocalizedHanzi) HasBusinessName() bool`

HasBusinessName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


