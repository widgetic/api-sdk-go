# RemoveLanguageFromTranslationAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**Translation**](Translation.md) |  | 
**Message** | Pointer to **string** |  | [optional] 

## Methods

### NewRemoveLanguageFromTranslationAnswer

`func NewRemoveLanguageFromTranslationAnswer(success bool, data Translation, ) *RemoveLanguageFromTranslationAnswer`

NewRemoveLanguageFromTranslationAnswer instantiates a new RemoveLanguageFromTranslationAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRemoveLanguageFromTranslationAnswerWithDefaults

`func NewRemoveLanguageFromTranslationAnswerWithDefaults() *RemoveLanguageFromTranslationAnswer`

NewRemoveLanguageFromTranslationAnswerWithDefaults instantiates a new RemoveLanguageFromTranslationAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *RemoveLanguageFromTranslationAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *RemoveLanguageFromTranslationAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *RemoveLanguageFromTranslationAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *RemoveLanguageFromTranslationAnswer) GetData() Translation`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *RemoveLanguageFromTranslationAnswer) GetDataOk() (*Translation, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *RemoveLanguageFromTranslationAnswer) SetData(v Translation)`

SetData sets Data field to given value.


### GetMessage

`func (o *RemoveLanguageFromTranslationAnswer) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *RemoveLanguageFromTranslationAnswer) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *RemoveLanguageFromTranslationAnswer) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *RemoveLanguageFromTranslationAnswer) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


