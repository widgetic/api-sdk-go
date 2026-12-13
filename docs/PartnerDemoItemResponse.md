# PartnerDemoItemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**PartnerDemoItem**](PartnerDemoItem.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewPartnerDemoItemResponse

`func NewPartnerDemoItemResponse(success bool, data PartnerDemoItem, ) *PartnerDemoItemResponse`

NewPartnerDemoItemResponse instantiates a new PartnerDemoItemResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPartnerDemoItemResponseWithDefaults

`func NewPartnerDemoItemResponseWithDefaults() *PartnerDemoItemResponse`

NewPartnerDemoItemResponseWithDefaults instantiates a new PartnerDemoItemResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *PartnerDemoItemResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *PartnerDemoItemResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *PartnerDemoItemResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *PartnerDemoItemResponse) GetData() PartnerDemoItem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *PartnerDemoItemResponse) GetDataOk() (*PartnerDemoItem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *PartnerDemoItemResponse) SetData(v PartnerDemoItem)`

SetData sets Data field to given value.


### GetMeta

`func (o *PartnerDemoItemResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *PartnerDemoItemResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *PartnerDemoItemResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *PartnerDemoItemResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


