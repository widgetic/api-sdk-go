# AddOrganizationDomainResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**Domain** | Pointer to [**OrganizationDomain**](OrganizationDomain.md) |  | [optional] 

## Methods

### NewAddOrganizationDomainResponseData

`func NewAddOrganizationDomainResponseData() *AddOrganizationDomainResponseData`

NewAddOrganizationDomainResponseData instantiates a new AddOrganizationDomainResponseData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddOrganizationDomainResponseDataWithDefaults

`func NewAddOrganizationDomainResponseDataWithDefaults() *AddOrganizationDomainResponseData`

NewAddOrganizationDomainResponseDataWithDefaults instantiates a new AddOrganizationDomainResponseData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *AddOrganizationDomainResponseData) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AddOrganizationDomainResponseData) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AddOrganizationDomainResponseData) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *AddOrganizationDomainResponseData) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetDomain

`func (o *AddOrganizationDomainResponseData) GetDomain() OrganizationDomain`

GetDomain returns the Domain field if non-nil, zero value otherwise.

### GetDomainOk

`func (o *AddOrganizationDomainResponseData) GetDomainOk() (*OrganizationDomain, bool)`

GetDomainOk returns a tuple with the Domain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDomain

`func (o *AddOrganizationDomainResponseData) SetDomain(v OrganizationDomain)`

SetDomain sets Domain field to given value.

### HasDomain

`func (o *AddOrganizationDomainResponseData) HasDomain() bool`

HasDomain returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


