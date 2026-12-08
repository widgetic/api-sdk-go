# ABTestListAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**[]ABTest**](ABTest.md) |  | 
**Meta** | Pointer to [**ABTestListAnswerMeta**](ABTestListAnswerMeta.md) |  | [optional] 

## Methods

### NewABTestListAnswer

`func NewABTestListAnswer(success bool, data []ABTest, ) *ABTestListAnswer`

NewABTestListAnswer instantiates a new ABTestListAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestListAnswerWithDefaults

`func NewABTestListAnswerWithDefaults() *ABTestListAnswer`

NewABTestListAnswerWithDefaults instantiates a new ABTestListAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *ABTestListAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ABTestListAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ABTestListAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *ABTestListAnswer) GetData() []ABTest`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *ABTestListAnswer) GetDataOk() (*[]ABTest, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *ABTestListAnswer) SetData(v []ABTest)`

SetData sets Data field to given value.


### GetMeta

`func (o *ABTestListAnswer) GetMeta() ABTestListAnswerMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *ABTestListAnswer) GetMetaOk() (*ABTestListAnswerMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *ABTestListAnswer) SetMeta(v ABTestListAnswerMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *ABTestListAnswer) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


