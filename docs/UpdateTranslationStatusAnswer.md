# UpdateTranslationStatusAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**Translation**](Translation.md) |  | 
**Message** | Pointer to **string** |  | [optional] 

## Methods

### NewUpdateTranslationStatusAnswer

`func NewUpdateTranslationStatusAnswer(success bool, data Translation, ) *UpdateTranslationStatusAnswer`

NewUpdateTranslationStatusAnswer instantiates a new UpdateTranslationStatusAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateTranslationStatusAnswerWithDefaults

`func NewUpdateTranslationStatusAnswerWithDefaults() *UpdateTranslationStatusAnswer`

NewUpdateTranslationStatusAnswerWithDefaults instantiates a new UpdateTranslationStatusAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *UpdateTranslationStatusAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *UpdateTranslationStatusAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *UpdateTranslationStatusAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *UpdateTranslationStatusAnswer) GetData() Translation`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *UpdateTranslationStatusAnswer) GetDataOk() (*Translation, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *UpdateTranslationStatusAnswer) SetData(v Translation)`

SetData sets Data field to given value.


### GetMessage

`func (o *UpdateTranslationStatusAnswer) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *UpdateTranslationStatusAnswer) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *UpdateTranslationStatusAnswer) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *UpdateTranslationStatusAnswer) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


