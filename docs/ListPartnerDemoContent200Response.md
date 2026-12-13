# ListPartnerDemoContent200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**PartnerDemoContent**](PartnerDemoContent.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewListPartnerDemoContent200Response

`func NewListPartnerDemoContent200Response(success bool, data PartnerDemoContent, ) *ListPartnerDemoContent200Response`

NewListPartnerDemoContent200Response instantiates a new ListPartnerDemoContent200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListPartnerDemoContent200ResponseWithDefaults

`func NewListPartnerDemoContent200ResponseWithDefaults() *ListPartnerDemoContent200Response`

NewListPartnerDemoContent200ResponseWithDefaults instantiates a new ListPartnerDemoContent200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *ListPartnerDemoContent200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ListPartnerDemoContent200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ListPartnerDemoContent200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *ListPartnerDemoContent200Response) GetData() PartnerDemoContent`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ListPartnerDemoContent200Response) GetDataOk() (*PartnerDemoContent, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ListPartnerDemoContent200Response) SetData(v PartnerDemoContent)`

SetData sets Data field to given value.


### GetMeta

`func (o *ListPartnerDemoContent200Response) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ListPartnerDemoContent200Response) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ListPartnerDemoContent200Response) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ListPartnerDemoContent200Response) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


