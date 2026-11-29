# DesignDefaultsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**DesignDefaults**](DesignDefaults.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewDesignDefaultsResponse

`func NewDesignDefaultsResponse(success bool, data DesignDefaults, ) *DesignDefaultsResponse`

NewDesignDefaultsResponse instantiates a new DesignDefaultsResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDesignDefaultsResponseWithDefaults

`func NewDesignDefaultsResponseWithDefaults() *DesignDefaultsResponse`

NewDesignDefaultsResponseWithDefaults instantiates a new DesignDefaultsResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *DesignDefaultsResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *DesignDefaultsResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *DesignDefaultsResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *DesignDefaultsResponse) GetData() DesignDefaults`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *DesignDefaultsResponse) GetDataOk() (*DesignDefaults, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *DesignDefaultsResponse) SetData(v DesignDefaults)`

SetData sets Data field to given value.


### GetMeta

`func (o *DesignDefaultsResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *DesignDefaultsResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *DesignDefaultsResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *DesignDefaultsResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


