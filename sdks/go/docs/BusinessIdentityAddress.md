# BusinessIdentityAddress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StreetAddress** | Pointer to **[]string** | Allows the street address of the business to be held | [optional] 
**Country** | **string** | Allows the country of the business to be held. Use Alpha-2 Code as defined in the [ISO CountryCode ISO 3166-1](https://www.iso.org/obp/ui/#search) list. | 
**City** | Pointer to **string** | City | [optional] 
**StateOrProvince** | Pointer to **string** | State, province, or county of the business address, as defined by postal services. | [optional] 
**PostalCode** | Pointer to **string** | Postal code for the business | [optional] 

## Methods

### NewBusinessIdentityAddress

`func NewBusinessIdentityAddress(country string, ) *BusinessIdentityAddress`

NewBusinessIdentityAddress instantiates a new BusinessIdentityAddress object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBusinessIdentityAddressWithDefaults

`func NewBusinessIdentityAddressWithDefaults() *BusinessIdentityAddress`

NewBusinessIdentityAddressWithDefaults instantiates a new BusinessIdentityAddress object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStreetAddress

`func (o *BusinessIdentityAddress) GetStreetAddress() []string`

GetStreetAddress returns the StreetAddress field if non-nil, zero value otherwise.

### GetStreetAddressOk

`func (o *BusinessIdentityAddress) GetStreetAddressOk() (*[]string, bool)`

GetStreetAddressOk returns a tuple with the StreetAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStreetAddress

`func (o *BusinessIdentityAddress) SetStreetAddress(v []string)`

SetStreetAddress sets StreetAddress field to given value.

### HasStreetAddress

`func (o *BusinessIdentityAddress) HasStreetAddress() bool`

HasStreetAddress returns a boolean if a field has been set.

### GetCountry

`func (o *BusinessIdentityAddress) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *BusinessIdentityAddress) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *BusinessIdentityAddress) SetCountry(v string)`

SetCountry sets Country field to given value.


### GetCity

`func (o *BusinessIdentityAddress) GetCity() string`

GetCity returns the City field if non-nil, zero value otherwise.

### GetCityOk

`func (o *BusinessIdentityAddress) GetCityOk() (*string, bool)`

GetCityOk returns a tuple with the City field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCity

`func (o *BusinessIdentityAddress) SetCity(v string)`

SetCity sets City field to given value.

### HasCity

`func (o *BusinessIdentityAddress) HasCity() bool`

HasCity returns a boolean if a field has been set.

### GetStateOrProvince

`func (o *BusinessIdentityAddress) GetStateOrProvince() string`

GetStateOrProvince returns the StateOrProvince field if non-nil, zero value otherwise.

### GetStateOrProvinceOk

`func (o *BusinessIdentityAddress) GetStateOrProvinceOk() (*string, bool)`

GetStateOrProvinceOk returns a tuple with the StateOrProvince field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStateOrProvince

`func (o *BusinessIdentityAddress) SetStateOrProvince(v string)`

SetStateOrProvince sets StateOrProvince field to given value.

### HasStateOrProvince

`func (o *BusinessIdentityAddress) HasStateOrProvince() bool`

HasStateOrProvince returns a boolean if a field has been set.

### GetPostalCode

`func (o *BusinessIdentityAddress) GetPostalCode() string`

GetPostalCode returns the PostalCode field if non-nil, zero value otherwise.

### GetPostalCodeOk

`func (o *BusinessIdentityAddress) GetPostalCodeOk() (*string, bool)`

GetPostalCodeOk returns a tuple with the PostalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostalCode

`func (o *BusinessIdentityAddress) SetPostalCode(v string)`

SetPostalCode sets PostalCode field to given value.

### HasPostalCode

`func (o *BusinessIdentityAddress) HasPostalCode() bool`

HasPostalCode returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


