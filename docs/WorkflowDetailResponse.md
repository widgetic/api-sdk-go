# WorkflowDetailResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**WorkflowDetail**](WorkflowDetail.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewWorkflowDetailResponse

`func NewWorkflowDetailResponse(success bool, data WorkflowDetail, ) *WorkflowDetailResponse`

NewWorkflowDetailResponse instantiates a new WorkflowDetailResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWorkflowDetailResponseWithDefaults

`func NewWorkflowDetailResponseWithDefaults() *WorkflowDetailResponse`

NewWorkflowDetailResponseWithDefaults instantiates a new WorkflowDetailResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *WorkflowDetailResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *WorkflowDetailResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *WorkflowDetailResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *WorkflowDetailResponse) GetData() WorkflowDetail`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *WorkflowDetailResponse) GetDataOk() (*WorkflowDetail, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *WorkflowDetailResponse) SetData(v WorkflowDetail)`

SetData sets Data field to given value.


### GetMeta

`func (o *WorkflowDetailResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *WorkflowDetailResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *WorkflowDetailResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *WorkflowDetailResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


