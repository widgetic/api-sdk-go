# StopWorkspaceABTestAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**ABTest**](ABTest.md) |  | 
**Message** | Pointer to **string** |  | [optional] 

## Methods

### NewStopWorkspaceABTestAnswer

`func NewStopWorkspaceABTestAnswer(success bool, data ABTest, ) *StopWorkspaceABTestAnswer`

NewStopWorkspaceABTestAnswer instantiates a new StopWorkspaceABTestAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewStopWorkspaceABTestAnswerWithDefaults

`func NewStopWorkspaceABTestAnswerWithDefaults() *StopWorkspaceABTestAnswer`

NewStopWorkspaceABTestAnswerWithDefaults instantiates a new StopWorkspaceABTestAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *StopWorkspaceABTestAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *StopWorkspaceABTestAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *StopWorkspaceABTestAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *StopWorkspaceABTestAnswer) GetData() ABTest`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *StopWorkspaceABTestAnswer) GetDataOk() (*ABTest, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *StopWorkspaceABTestAnswer) SetData(v ABTest)`

SetData sets Data field to given value.


### GetMessage

`func (o *StopWorkspaceABTestAnswer) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *StopWorkspaceABTestAnswer) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *StopWorkspaceABTestAnswer) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *StopWorkspaceABTestAnswer) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


