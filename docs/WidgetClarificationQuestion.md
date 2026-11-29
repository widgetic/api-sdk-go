# WidgetClarificationQuestion

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | &#x60;q1&#x60;, &#x60;q2&#x60;, ... | 
**Question** | **string** |  | 
**RecommendedWord** | **string** | The localized word placed in parentheses on the recommended option&#39;s label (default &#x60;Recommended&#x60;). | 
**Options** | [**[]WidgetClarificationOption**](WidgetClarificationOption.md) | Two to five options with the recommended one first; empty for a question answered in words only. | 
**AllowOther** | **bool** | Whether the person may answer in their own words (the \&quot;Other...\&quot; row). Always true when there are no options. | 
**AllowMultiple** | **bool** | Whether the person may choose more than one option. The assistant sets it for each question on its own: false (one answer) unless the answer can hold several things at once (which sections, which platforms), so a card may mix both kinds. Always false when there are fewer than two options. Several choices go back in one &#x60;answer&#x60;, one per line. | 

## Methods

### NewWidgetClarificationQuestion

`func NewWidgetClarificationQuestion(id string, question string, recommendedWord string, options []WidgetClarificationOption, allowOther bool, allowMultiple bool, ) *WidgetClarificationQuestion`

NewWidgetClarificationQuestion instantiates a new WidgetClarificationQuestion object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetClarificationQuestionWithDefaults

`func NewWidgetClarificationQuestionWithDefaults() *WidgetClarificationQuestion`

NewWidgetClarificationQuestionWithDefaults instantiates a new WidgetClarificationQuestion object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *WidgetClarificationQuestion) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *WidgetClarificationQuestion) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *WidgetClarificationQuestion) SetId(v string)`

SetId sets Id field to given value.


### GetQuestion

`func (o *WidgetClarificationQuestion) GetQuestion() string`

GetQuestion returns the Question field if non-nil, zero value otherwise.

### GetQuestionOk

`func (o *WidgetClarificationQuestion) GetQuestionOk() (*string, bool)`

GetQuestionOk returns a tuple with the Question field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuestion

`func (o *WidgetClarificationQuestion) SetQuestion(v string)`

SetQuestion sets Question field to given value.


### GetRecommendedWord

`func (o *WidgetClarificationQuestion) GetRecommendedWord() string`

GetRecommendedWord returns the RecommendedWord field if non-nil, zero value otherwise.

### GetRecommendedWordOk

`func (o *WidgetClarificationQuestion) GetRecommendedWordOk() (*string, bool)`

GetRecommendedWordOk returns a tuple with the RecommendedWord field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommendedWord

`func (o *WidgetClarificationQuestion) SetRecommendedWord(v string)`

SetRecommendedWord sets RecommendedWord field to given value.


### GetOptions

`func (o *WidgetClarificationQuestion) GetOptions() []WidgetClarificationOption`

GetOptions returns the Options field if non-nil, zero value otherwise.

### GetOptionsOk

`func (o *WidgetClarificationQuestion) GetOptionsOk() (*[]WidgetClarificationOption, bool)`

GetOptionsOk returns a tuple with the Options field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOptions

`func (o *WidgetClarificationQuestion) SetOptions(v []WidgetClarificationOption)`

SetOptions sets Options field to given value.


### GetAllowOther

`func (o *WidgetClarificationQuestion) GetAllowOther() bool`

GetAllowOther returns the AllowOther field if non-nil, zero value otherwise.

### GetAllowOtherOk

`func (o *WidgetClarificationQuestion) GetAllowOtherOk() (*bool, bool)`

GetAllowOtherOk returns a tuple with the AllowOther field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowOther

`func (o *WidgetClarificationQuestion) SetAllowOther(v bool)`

SetAllowOther sets AllowOther field to given value.


### GetAllowMultiple

`func (o *WidgetClarificationQuestion) GetAllowMultiple() bool`

GetAllowMultiple returns the AllowMultiple field if non-nil, zero value otherwise.

### GetAllowMultipleOk

`func (o *WidgetClarificationQuestion) GetAllowMultipleOk() (*bool, bool)`

GetAllowMultipleOk returns a tuple with the AllowMultiple field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAllowMultiple

`func (o *WidgetClarificationQuestion) SetAllowMultiple(v bool)`

SetAllowMultiple sets AllowMultiple field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


