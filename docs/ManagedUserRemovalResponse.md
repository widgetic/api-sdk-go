# ManagedUserRemovalResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**ManagedUserRemoval**](ManagedUserRemoval.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewManagedUserRemovalResponse

`func NewManagedUserRemovalResponse(success bool, data ManagedUserRemoval, ) *ManagedUserRemovalResponse`

NewManagedUserRemovalResponse instantiates a new ManagedUserRemovalResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewManagedUserRemovalResponseWithDefaults

`func NewManagedUserRemovalResponseWithDefaults() *ManagedUserRemovalResponse`

NewManagedUserRemovalResponseWithDefaults instantiates a new ManagedUserRemovalResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *ManagedUserRemovalResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ManagedUserRemovalResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ManagedUserRemovalResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *ManagedUserRemovalResponse) GetData() ManagedUserRemoval`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ManagedUserRemovalResponse) GetDataOk() (*ManagedUserRemoval, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ManagedUserRemovalResponse) SetData(v ManagedUserRemoval)`

SetData sets Data field to given value.


### GetMeta

`func (o *ManagedUserRemovalResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ManagedUserRemovalResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ManagedUserRemovalResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ManagedUserRemovalResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


