# GetAvailableMetricsAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**[]GetAvailableMetricsAnswerDataInner**](GetAvailableMetricsAnswerDataInner.md) |  | 

## Methods

### NewGetAvailableMetricsAnswer

`func NewGetAvailableMetricsAnswer(success bool, data []GetAvailableMetricsAnswerDataInner, ) *GetAvailableMetricsAnswer`

NewGetAvailableMetricsAnswer instantiates a new GetAvailableMetricsAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetAvailableMetricsAnswerWithDefaults

`func NewGetAvailableMetricsAnswerWithDefaults() *GetAvailableMetricsAnswer`

NewGetAvailableMetricsAnswerWithDefaults instantiates a new GetAvailableMetricsAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *GetAvailableMetricsAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *GetAvailableMetricsAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *GetAvailableMetricsAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *GetAvailableMetricsAnswer) GetData() []GetAvailableMetricsAnswerDataInner`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *GetAvailableMetricsAnswer) GetDataOk() (*[]GetAvailableMetricsAnswerDataInner, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *GetAvailableMetricsAnswer) SetData(v []GetAvailableMetricsAnswerDataInner)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


