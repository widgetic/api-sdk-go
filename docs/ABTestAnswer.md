# ABTestAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**ABTest**](ABTest.md) |  | 

## Methods

### NewABTestAnswer

`func NewABTestAnswer(success bool, data ABTest, ) *ABTestAnswer`

NewABTestAnswer instantiates a new ABTestAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestAnswerWithDefaults

`func NewABTestAnswerWithDefaults() *ABTestAnswer`

NewABTestAnswerWithDefaults instantiates a new ABTestAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *ABTestAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ABTestAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ABTestAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *ABTestAnswer) GetData() ABTest`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ABTestAnswer) GetDataOk() (*ABTest, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ABTestAnswer) SetData(v ABTest)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


