# GetCompositionABGoalTargetsAnswerDataGoalsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Metric** | Pointer to **string** | One of the goals &#x60;GET /metrics/available&#x60; lists | [optional] 
**Label** | Pointer to **string** | What a person recognises, specific to this widget | [optional] 
**Description** | Pointer to **string** | One sentence on what is counted | [optional] 
**Selector** | Pointer to **string** | The element that counts, to store as a version&#39;s goalTarget; absent means anywhere in the widget | [optional] 
**Recommended** | Pointer to **bool** | The goal most customers of this widget will want; at most one per widget | [optional] 

## Methods

### NewGetCompositionABGoalTargetsAnswerDataGoalsInner

`func NewGetCompositionABGoalTargetsAnswerDataGoalsInner() *GetCompositionABGoalTargetsAnswerDataGoalsInner`

NewGetCompositionABGoalTargetsAnswerDataGoalsInner instantiates a new GetCompositionABGoalTargetsAnswerDataGoalsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetCompositionABGoalTargetsAnswerDataGoalsInnerWithDefaults

`func NewGetCompositionABGoalTargetsAnswerDataGoalsInnerWithDefaults() *GetCompositionABGoalTargetsAnswerDataGoalsInner`

NewGetCompositionABGoalTargetsAnswerDataGoalsInnerWithDefaults instantiates a new GetCompositionABGoalTargetsAnswerDataGoalsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMetric

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetMetric() string`

GetMetric returns the Metric field if non-nil, zero value otherwise.

### GetMetricOk

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetMetricOk() (*string, bool)`

GetMetricOk returns a tuple with the Metric field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetric

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) SetMetric(v string)`

SetMetric sets Metric field to given value.

### HasMetric

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) HasMetric() bool`

HasMetric returns a boolean if a field has been set.

### GetLabel

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetDescription

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSelector

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetSelector() string`

GetSelector returns the Selector field if non-nil, zero value otherwise.

### GetSelectorOk

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetSelectorOk() (*string, bool)`

GetSelectorOk returns a tuple with the Selector field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelector

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) SetSelector(v string)`

SetSelector sets Selector field to given value.

### HasSelector

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) HasSelector() bool`

HasSelector returns a boolean if a field has been set.

### GetRecommended

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetRecommended() bool`

GetRecommended returns the Recommended field if non-nil, zero value otherwise.

### GetRecommendedOk

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) GetRecommendedOk() (*bool, bool)`

GetRecommendedOk returns a tuple with the Recommended field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommended

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) SetRecommended(v bool)`

SetRecommended sets Recommended field to given value.

### HasRecommended

`func (o *GetCompositionABGoalTargetsAnswerDataGoalsInner) HasRecommended() bool`

HasRecommended returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


