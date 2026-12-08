# UpdateOrganizationApiKeyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | New name for the API key | [optional] 
**IsActive** | Pointer to **bool** | Active status | [optional] 

## Methods

### NewUpdateOrganizationApiKeyRequest

`func NewUpdateOrganizationApiKeyRequest() *UpdateOrganizationApiKeyRequest`

NewUpdateOrganizationApiKeyRequest instantiates a new UpdateOrganizationApiKeyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateOrganizationApiKeyRequestWithDefaults

`func NewUpdateOrganizationApiKeyRequestWithDefaults() *UpdateOrganizationApiKeyRequest`

NewUpdateOrganizationApiKeyRequestWithDefaults instantiates a new UpdateOrganizationApiKeyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *UpdateOrganizationApiKeyRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateOrganizationApiKeyRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateOrganizationApiKeyRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateOrganizationApiKeyRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetIsActive

`func (o *UpdateOrganizationApiKeyRequest) GetIsActive() bool`

GetIsActive returns the IsActive field if non-nil, zero value otherwise.

### GetIsActiveOk

`func (o *UpdateOrganizationApiKeyRequest) GetIsActiveOk() (*bool, bool)`

GetIsActiveOk returns a tuple with the IsActive field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsActive

`func (o *UpdateOrganizationApiKeyRequest) SetIsActive(v bool)`

SetIsActive sets IsActive field to given value.

### HasIsActive

`func (o *UpdateOrganizationApiKeyRequest) HasIsActive() bool`

HasIsActive returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


