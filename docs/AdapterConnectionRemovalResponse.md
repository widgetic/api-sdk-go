# AdapterConnectionRemovalResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**AdapterConnectionRemoval**](AdapterConnectionRemoval.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewAdapterConnectionRemovalResponse

`func NewAdapterConnectionRemovalResponse(success bool, data AdapterConnectionRemoval, ) *AdapterConnectionRemovalResponse`

NewAdapterConnectionRemovalResponse instantiates a new AdapterConnectionRemovalResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAdapterConnectionRemovalResponseWithDefaults

`func NewAdapterConnectionRemovalResponseWithDefaults() *AdapterConnectionRemovalResponse`

NewAdapterConnectionRemovalResponseWithDefaults instantiates a new AdapterConnectionRemovalResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *AdapterConnectionRemovalResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *AdapterConnectionRemovalResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *AdapterConnectionRemovalResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *AdapterConnectionRemovalResponse) GetData() AdapterConnectionRemoval`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *AdapterConnectionRemovalResponse) GetDataOk() (*AdapterConnectionRemoval, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *AdapterConnectionRemovalResponse) SetData(v AdapterConnectionRemoval)`

SetData sets Data field to given value.


### GetMeta

`func (o *AdapterConnectionRemovalResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *AdapterConnectionRemovalResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *AdapterConnectionRemovalResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *AdapterConnectionRemovalResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


