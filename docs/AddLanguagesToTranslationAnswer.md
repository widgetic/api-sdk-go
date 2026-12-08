# AddLanguagesToTranslationAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**Translation**](Translation.md) |  | 
**Message** | Pointer to **string** |  | [optional] 

## Methods

### NewAddLanguagesToTranslationAnswer

`func NewAddLanguagesToTranslationAnswer(success bool, data Translation, ) *AddLanguagesToTranslationAnswer`

NewAddLanguagesToTranslationAnswer instantiates a new AddLanguagesToTranslationAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddLanguagesToTranslationAnswerWithDefaults

`func NewAddLanguagesToTranslationAnswerWithDefaults() *AddLanguagesToTranslationAnswer`

NewAddLanguagesToTranslationAnswerWithDefaults instantiates a new AddLanguagesToTranslationAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *AddLanguagesToTranslationAnswer) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *AddLanguagesToTranslationAnswer) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *AddLanguagesToTranslationAnswer) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *AddLanguagesToTranslationAnswer) GetData() Translation`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *AddLanguagesToTranslationAnswer) GetDataOk() (*Translation, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *AddLanguagesToTranslationAnswer) SetData(v Translation)`

SetData sets Data field to given value.


### GetMessage

`func (o *AddLanguagesToTranslationAnswer) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *AddLanguagesToTranslationAnswer) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *AddLanguagesToTranslationAnswer) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *AddLanguagesToTranslationAnswer) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


