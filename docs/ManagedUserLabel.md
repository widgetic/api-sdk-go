# ManagedUserLabel

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | The composition, widget, upload or workflow | 
**ManagedUserId** | **NullableString** | Widgetic&#39;s id for the managed user it is filed under now, or &#x60;null&#x60; when it is filed under no one (it is your own) | 

## Methods

### NewManagedUserLabel

`func NewManagedUserLabel(id string, managedUserId NullableString, ) *ManagedUserLabel`

NewManagedUserLabel instantiates a new ManagedUserLabel object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedUserLabelWithDefaults

`func NewManagedUserLabelWithDefaults() *ManagedUserLabel`

NewManagedUserLabelWithDefaults instantiates a new ManagedUserLabel object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ManagedUserLabel) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ManagedUserLabel) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ManagedUserLabel) SetId(v string)`

SetId sets Id field to given value.


### GetManagedUserId

`func (o *ManagedUserLabel) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *ManagedUserLabel) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *ManagedUserLabel) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.


### SetManagedUserIdNil

`func (o *ManagedUserLabel) SetManagedUserIdNil(b bool)`

 SetManagedUserIdNil sets the value for ManagedUserId to be an explicit nil

### UnsetManagedUserId
`func (o *ManagedUserLabel) UnsetManagedUserId()`

UnsetManagedUserId ensures that no value is present for ManagedUserId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


