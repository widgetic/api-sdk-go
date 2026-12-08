# SetWorkspaceABTestDurationAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**ABTest**](ABTest.md) |  | 
**Message** | Pointer to **string** |  | [optional] 

## Methods

### NewSetWorkspaceABTestDurationAnswer

`func NewSetWorkspaceABTestDurationAnswer(success bool, data ABTest, ) *SetWorkspaceABTestDurationAnswer`

NewSetWorkspaceABTestDurationAnswer instantiates a new SetWorkspaceABTestDurationAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSetWorkspaceABTestDurationAnswerWithDefaults

`func NewSetWorkspaceABTestDurationAnswerWithDefaults() *SetWorkspaceABTestDurationAnswer`

NewSetWorkspaceABTestDurationAnswerWithDefaults instantiates a new SetWorkspaceABTestDurationAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *SetWorkspaceABTestDurationAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *SetWorkspaceABTestDurationAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *SetWorkspaceABTestDurationAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *SetWorkspaceABTestDurationAnswer) GetData() ABTest`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *SetWorkspaceABTestDurationAnswer) GetDataOk() (*ABTest, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *SetWorkspaceABTestDurationAnswer) SetData(v ABTest)`

SetData sets Data field to given value.


### GetMessage

`func (o *SetWorkspaceABTestDurationAnswer) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *SetWorkspaceABTestDurationAnswer) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *SetWorkspaceABTestDurationAnswer) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *SetWorkspaceABTestDurationAnswer) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


