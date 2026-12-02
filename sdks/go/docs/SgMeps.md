# SgMeps

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankName** | **string** | The name of the identity&#39;s bank | 
**BankBranchCity** | Pointer to **string** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**SwiftCode** | **string** | SWIFT/BIC code of the identity&#39;s bank. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | 
**AccountNumber** | **string** | The identity&#39;s bank account number | 
**AccountHolderName** | **string** | Name of the account holder | 

## Methods

### NewSgMeps

`func NewSgMeps(bankName string, swiftCode string, accountNumber string, accountHolderName string, ) *SgMeps`

NewSgMeps instantiates a new SgMeps object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSgMepsWithDefaults

`func NewSgMepsWithDefaults() *SgMeps`

NewSgMepsWithDefaults instantiates a new SgMeps object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBankName

`func (o *SgMeps) GetBankName() string`

GetBankName returns the BankName field if non-nil, zero value otherwise.

### GetBankNameOk

`func (o *SgMeps) GetBankNameOk() (*string, bool)`

GetBankNameOk returns a tuple with the BankName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBankName

`func (o *SgMeps) SetBankName(v string)`

SetBankName sets BankName field to given value.


### GetBankBranchCity

`func (o *SgMeps) GetBankBranchCity() string`

GetBankBranchCity returns the BankBranchCity field if non-nil, zero value otherwise.

### GetBankBranchCityOk

`func (o *SgMeps) GetBankBranchCityOk() (*string, bool)`

GetBankBranchCityOk returns a tuple with the BankBranchCity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBankBranchCity

`func (o *SgMeps) SetBankBranchCity(v string)`

SetBankBranchCity sets BankBranchCity field to given value.

### HasBankBranchCity

`func (o *SgMeps) HasBankBranchCity() bool`

HasBankBranchCity returns a boolean if a field has been set.

### GetSwiftCode

`func (o *SgMeps) GetSwiftCode() string`

GetSwiftCode returns the SwiftCode field if non-nil, zero value otherwise.

### GetSwiftCodeOk

`func (o *SgMeps) GetSwiftCodeOk() (*string, bool)`

GetSwiftCodeOk returns a tuple with the SwiftCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSwiftCode

`func (o *SgMeps) SetSwiftCode(v string)`

SetSwiftCode sets SwiftCode field to given value.


### GetAccountNumber

`func (o *SgMeps) GetAccountNumber() string`

GetAccountNumber returns the AccountNumber field if non-nil, zero value otherwise.

### GetAccountNumberOk

`func (o *SgMeps) GetAccountNumberOk() (*string, bool)`

GetAccountNumberOk returns a tuple with the AccountNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountNumber

`func (o *SgMeps) SetAccountNumber(v string)`

SetAccountNumber sets AccountNumber field to given value.


### GetAccountHolderName

`func (o *SgMeps) GetAccountHolderName() string`

GetAccountHolderName returns the AccountHolderName field if non-nil, zero value otherwise.

### GetAccountHolderNameOk

`func (o *SgMeps) GetAccountHolderNameOk() (*string, bool)`

GetAccountHolderNameOk returns a tuple with the AccountHolderName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountHolderName

`func (o *SgMeps) SetAccountHolderName(v string)`

SetAccountHolderName sets AccountHolderName field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


