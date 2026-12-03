# PhNrps

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BankName** | **string** | The name of the identity&#39;s bank | 
**BankBranchCity** | Pointer to **string** | The city of the identity&#39;s bank branch. Optional on every bank payout corridor and not enforced by the API. If your organization works with Ripple&#39;s Australian entity, supply it on every financial instrument you create, whatever the destination corridor. Omitting it does not return an error. However, a value that does not match the permitted characters, or exceeds 50 characters, fails financial instrument create and update with 400 Bad Request (USR_109). An update replaces the stored financial instrument, so include this field in every update, not only at creation.  | [optional] 
**BankCode** | **string** | Legacy bank code or Ripple Bank Code (RBC) for the destination bank or e-wallet in the Philippines. See the Bank Codes resource in Ripple Docs for the authoritative list of supported values. | 
**AccountNumber** | **string** | The identity&#39;s bank account number | 

## Methods

### NewPhNrps

`func NewPhNrps(bankName string, bankCode string, accountNumber string, ) *PhNrps`

NewPhNrps instantiates a new PhNrps object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPhNrpsWithDefaults

`func NewPhNrpsWithDefaults() *PhNrps`

NewPhNrpsWithDefaults instantiates a new PhNrps object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBankName

`func (o *PhNrps) GetBankName() string`

GetBankName returns the BankName field if non-nil, zero value otherwise.

### GetBankNameOk

`func (o *PhNrps) GetBankNameOk() (*string, bool)`

GetBankNameOk returns a tuple with the BankName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBankName

`func (o *PhNrps) SetBankName(v string)`

SetBankName sets BankName field to given value.


### GetBankBranchCity

`func (o *PhNrps) GetBankBranchCity() string`

GetBankBranchCity returns the BankBranchCity field if non-nil, zero value otherwise.

### GetBankBranchCityOk

`func (o *PhNrps) GetBankBranchCityOk() (*string, bool)`

GetBankBranchCityOk returns a tuple with the BankBranchCity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBankBranchCity

`func (o *PhNrps) SetBankBranchCity(v string)`

SetBankBranchCity sets BankBranchCity field to given value.

### HasBankBranchCity

`func (o *PhNrps) HasBankBranchCity() bool`

HasBankBranchCity returns a boolean if a field has been set.

### GetBankCode

`func (o *PhNrps) GetBankCode() string`

GetBankCode returns the BankCode field if non-nil, zero value otherwise.

### GetBankCodeOk

`func (o *PhNrps) GetBankCodeOk() (*string, bool)`

GetBankCodeOk returns a tuple with the BankCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBankCode

`func (o *PhNrps) SetBankCode(v string)`

SetBankCode sets BankCode field to given value.


### GetAccountNumber

`func (o *PhNrps) GetAccountNumber() string`

GetAccountNumber returns the AccountNumber field if non-nil, zero value otherwise.

### GetAccountNumberOk

`func (o *PhNrps) GetAccountNumberOk() (*string, bool)`

GetAccountNumberOk returns a tuple with the AccountNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountNumber

`func (o *PhNrps) SetAccountNumber(v string)`

SetAccountNumber sets AccountNumber field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


