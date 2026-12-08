# CheckWorkspaceABTestAutoStopAnswerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** | Always &#x60;true&#x60; on a success. | 
**Data** | [**CheckWorkspaceABTestAutoStopAnswer**](CheckWorkspaceABTestAutoStopAnswer.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewCheckWorkspaceABTestAutoStopAnswerResponse

`func NewCheckWorkspaceABTestAutoStopAnswerResponse(success bool, data CheckWorkspaceABTestAutoStopAnswer, ) *CheckWorkspaceABTestAutoStopAnswerResponse`

NewCheckWorkspaceABTestAutoStopAnswerResponse instantiates a new CheckWorkspaceABTestAutoStopAnswerResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckWorkspaceABTestAutoStopAnswerResponseWithDefaults

`func NewCheckWorkspaceABTestAutoStopAnswerResponseWithDefaults() *CheckWorkspaceABTestAutoStopAnswerResponse`

NewCheckWorkspaceABTestAutoStopAnswerResponseWithDefaults instantiates a new CheckWorkspaceABTestAutoStopAnswerResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) GetData() CheckWorkspaceABTestAutoStopAnswer`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) GetDataOk() (*CheckWorkspaceABTestAutoStopAnswer, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) SetData(v CheckWorkspaceABTestAutoStopAnswer)`

SetData sets Data field to given value.


### GetMeta

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *CheckWorkspaceABTestAutoStopAnswerResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


