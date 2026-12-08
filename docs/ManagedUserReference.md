# ManagedUserReference

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ManagedUserId** | Pointer to **string** | Widgetic&#39;s id for the managed user (the &#x60;id&#x60; the managed user was answered with when you created it) | [optional] 
**ManagedUserExternalId** | Pointer to **string** | Your own identifier for the managed user, the &#x60;externalId&#x60; you gave when you created it | [optional] 

## Methods

### NewManagedUserReference

`func NewManagedUserReference() *ManagedUserReference`

NewManagedUserReference instantiates a new ManagedUserReference object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedUserReferenceWithDefaults

`func NewManagedUserReferenceWithDefaults() *ManagedUserReference`

NewManagedUserReferenceWithDefaults instantiates a new ManagedUserReference object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetManagedUserId

`func (o *ManagedUserReference) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *ManagedUserReference) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *ManagedUserReference) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.

### HasManagedUserId

`func (o *ManagedUserReference) HasManagedUserId() bool`

HasManagedUserId returns a boolean if a field has been set.

### GetManagedUserExternalId

`func (o *ManagedUserReference) GetManagedUserExternalId() string`

GetManagedUserExternalId returns the ManagedUserExternalId field if non-nil, zero value otherwise.

### GetManagedUserExternalIdOk

`func (o *ManagedUserReference) GetManagedUserExternalIdOk() (*string, bool)`

GetManagedUserExternalIdOk returns a tuple with the ManagedUserExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserExternalId

`func (o *ManagedUserReference) SetManagedUserExternalId(v string)`

SetManagedUserExternalId sets ManagedUserExternalId field to given value.

### HasManagedUserExternalId

`func (o *ManagedUserReference) HasManagedUserExternalId() bool`

HasManagedUserExternalId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


