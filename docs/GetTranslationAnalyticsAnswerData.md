# GetTranslationAnalyticsAnswerData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalViews** | Pointer to **int32** |  | [optional] 
**LanguageBreakdown** | Pointer to [**[]GetTranslationAnalyticsAnswerDataLanguageBreakdownInner**](GetTranslationAnalyticsAnswerDataLanguageBreakdownInner.md) |  | [optional] 
**TopPerformingLanguages** | Pointer to [**[]GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner**](GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner.md) |  | [optional] 
**CompletionStatus** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewGetTranslationAnalyticsAnswerData

`func NewGetTranslationAnalyticsAnswerData() *GetTranslationAnalyticsAnswerData`

NewGetTranslationAnalyticsAnswerData instantiates a new GetTranslationAnalyticsAnswerData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetTranslationAnalyticsAnswerDataWithDefaults

`func NewGetTranslationAnalyticsAnswerDataWithDefaults() *GetTranslationAnalyticsAnswerData`

NewGetTranslationAnalyticsAnswerDataWithDefaults instantiates a new GetTranslationAnalyticsAnswerData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalViews

`func (o *GetTranslationAnalyticsAnswerData) GetTotalViews() int32`

GetTotalViews returns the TotalViews field if non-nil, zero value otherwise.

### GetTotalViewsOk

`func (o *GetTranslationAnalyticsAnswerData) GetTotalViewsOk() (*int32, bool)`

GetTotalViewsOk returns a tuple with the TotalViews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalViews

`func (o *GetTranslationAnalyticsAnswerData) SetTotalViews(v int32)`

SetTotalViews sets TotalViews field to given value.

### HasTotalViews

`func (o *GetTranslationAnalyticsAnswerData) HasTotalViews() bool`

HasTotalViews returns a boolean if a field has been set.

### GetLanguageBreakdown

`func (o *GetTranslationAnalyticsAnswerData) GetLanguageBreakdown() []GetTranslationAnalyticsAnswerDataLanguageBreakdownInner`

GetLanguageBreakdown returns the LanguageBreakdown field if non-nil, zero value otherwise.

### GetLanguageBreakdownOk

`func (o *GetTranslationAnalyticsAnswerData) GetLanguageBreakdownOk() (*[]GetTranslationAnalyticsAnswerDataLanguageBreakdownInner, bool)`

GetLanguageBreakdownOk returns a tuple with the LanguageBreakdown field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguageBreakdown

`func (o *GetTranslationAnalyticsAnswerData) SetLanguageBreakdown(v []GetTranslationAnalyticsAnswerDataLanguageBreakdownInner)`

SetLanguageBreakdown sets LanguageBreakdown field to given value.

### HasLanguageBreakdown

`func (o *GetTranslationAnalyticsAnswerData) HasLanguageBreakdown() bool`

HasLanguageBreakdown returns a boolean if a field has been set.

### GetTopPerformingLanguages

`func (o *GetTranslationAnalyticsAnswerData) GetTopPerformingLanguages() []GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner`

GetTopPerformingLanguages returns the TopPerformingLanguages field if non-nil, zero value otherwise.

### GetTopPerformingLanguagesOk

`func (o *GetTranslationAnalyticsAnswerData) GetTopPerformingLanguagesOk() (*[]GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner, bool)`

GetTopPerformingLanguagesOk returns a tuple with the TopPerformingLanguages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTopPerformingLanguages

`func (o *GetTranslationAnalyticsAnswerData) SetTopPerformingLanguages(v []GetTranslationAnalyticsAnswerDataTopPerformingLanguagesInner)`

SetTopPerformingLanguages sets TopPerformingLanguages field to given value.

### HasTopPerformingLanguages

`func (o *GetTranslationAnalyticsAnswerData) HasTopPerformingLanguages() bool`

HasTopPerformingLanguages returns a boolean if a field has been set.

### GetCompletionStatus

`func (o *GetTranslationAnalyticsAnswerData) GetCompletionStatus() map[string]interface{}`

GetCompletionStatus returns the CompletionStatus field if non-nil, zero value otherwise.

### GetCompletionStatusOk

`func (o *GetTranslationAnalyticsAnswerData) GetCompletionStatusOk() (*map[string]interface{}, bool)`

GetCompletionStatusOk returns a tuple with the CompletionStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletionStatus

`func (o *GetTranslationAnalyticsAnswerData) SetCompletionStatus(v map[string]interface{})`

SetCompletionStatus sets CompletionStatus field to given value.

### HasCompletionStatus

`func (o *GetTranslationAnalyticsAnswerData) HasCompletionStatus() bool`

HasCompletionStatus returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


