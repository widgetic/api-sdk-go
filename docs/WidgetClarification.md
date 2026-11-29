# WidgetClarification

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** | The sentence that introduces the card. | 
**Questions** | [**[]WidgetClarificationQuestion**](WidgetClarificationQuestion.md) |  | 
**FilesRead** | **[]string** | The paths of the widget&#39;s files the questions were judged against, for a \&quot;Read N files\&quot; row. | 

## Methods

### NewWidgetClarification

`func NewWidgetClarification(message string, questions []WidgetClarificationQuestion, filesRead []string, ) *WidgetClarification`

NewWidgetClarification instantiates a new WidgetClarification object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetClarificationWithDefaults

`func NewWidgetClarificationWithDefaults() *WidgetClarification`

NewWidgetClarificationWithDefaults instantiates a new WidgetClarification object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *WidgetClarification) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *WidgetClarification) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *WidgetClarification) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetQuestions

`func (o *WidgetClarification) GetQuestions() []WidgetClarificationQuestion`

GetQuestions returns the Questions field if non-nil, zero value otherwise.

### GetQuestionsOk

`func (o *WidgetClarification) GetQuestionsOk() (*[]WidgetClarificationQuestion, bool)`

GetQuestionsOk returns a tuple with the Questions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuestions

`func (o *WidgetClarification) SetQuestions(v []WidgetClarificationQuestion)`

SetQuestions sets Questions field to given value.


### GetFilesRead

`func (o *WidgetClarification) GetFilesRead() []string`

GetFilesRead returns the FilesRead field if non-nil, zero value otherwise.

### GetFilesReadOk

`func (o *WidgetClarification) GetFilesReadOk() (*[]string, bool)`

GetFilesReadOk returns a tuple with the FilesRead field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilesRead

`func (o *WidgetClarification) SetFilesRead(v []string)`

SetFilesRead sets FilesRead field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


