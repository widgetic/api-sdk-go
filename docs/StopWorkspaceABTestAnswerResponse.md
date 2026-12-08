# StopWorkspaceABTestAnswerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** | Always &#x60;true&#x60; on a success. | 
**Data** | [**StopWorkspaceABTestAnswer**](StopWorkspaceABTestAnswer.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewStopWorkspaceABTestAnswerResponse

`func NewStopWorkspaceABTestAnswerResponse(success bool, data StopWorkspaceABTestAnswer, ) *StopWorkspaceABTestAnswerResponse`

NewStopWorkspaceABTestAnswerResponse instantiates a new StopWorkspaceABTestAnswerResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStopWorkspaceABTestAnswerResponseWithDefaults

`func NewStopWorkspaceABTestAnswerResponseWithDefaults() *StopWorkspaceABTestAnswerResponse`

NewStopWorkspaceABTestAnswerResponseWithDefaults instantiates a new StopWorkspaceABTestAnswerResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *StopWorkspaceABTestAnswerResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *StopWorkspaceABTestAnswerResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *StopWorkspaceABTestAnswerResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *StopWorkspaceABTestAnswerResponse) GetData() StopWorkspaceABTestAnswer`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *StopWorkspaceABTestAnswerResponse) GetDataOk() (*StopWorkspaceABTestAnswer, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *StopWorkspaceABTestAnswerResponse) SetData(v StopWorkspaceABTestAnswer)`

SetData sets Data field to given value.


### GetMeta

`func (o *StopWorkspaceABTestAnswerResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *StopWorkspaceABTestAnswerResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *StopWorkspaceABTestAnswerResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *StopWorkspaceABTestAnswerResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


