# GetCompositionABGoalTargetsAnswerDataTargetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Selector** | Pointer to **string** | The selector to store as the version&#39;s goalTarget | [optional] 
**Label** | Pointer to **string** | What the element shows or is called | [optional] 
**Kind** | Pointer to **string** |  | [optional] 
**Tag** | Pointer to **string** |  | [optional] 
**Metrics** | Pointer to **[]string** | The goals this element can be the target of | [optional] 
**Preferred** | Pointer to **bool** | True for an element the widget marks with data-widgetic-goal | [optional] 
**MatchCount** | Pointer to **int32** | How many elements of the widget the selector matches; more than one means it is not specific | [optional] 

## Methods

### NewGetCompositionABGoalTargetsAnswerDataTargetsInner

`func NewGetCompositionABGoalTargetsAnswerDataTargetsInner() *GetCompositionABGoalTargetsAnswerDataTargetsInner`

NewGetCompositionABGoalTargetsAnswerDataTargetsInner instantiates a new GetCompositionABGoalTargetsAnswerDataTargetsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetCompositionABGoalTargetsAnswerDataTargetsInnerWithDefaults

`func NewGetCompositionABGoalTargetsAnswerDataTargetsInnerWithDefaults() *GetCompositionABGoalTargetsAnswerDataTargetsInner`

NewGetCompositionABGoalTargetsAnswerDataTargetsInnerWithDefaults instantiates a new GetCompositionABGoalTargetsAnswerDataTargetsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSelector

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetSelector() string`

GetSelector returns the Selector field if non-nil, zero value otherwise.

### GetSelectorOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetSelectorOk() (*string, bool)`

GetSelectorOk returns a tuple with the Selector field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelector

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetSelector(v string)`

SetSelector sets Selector field to given value.

### HasSelector

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasSelector() bool`

HasSelector returns a boolean if a field has been set.

### GetLabel

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetLabel() string`

GetLabel returns the Label field if non-nil, zero value otherwise.

### GetLabelOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetLabelOk() (*string, bool)`

GetLabelOk returns a tuple with the Label field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLabel

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetLabel(v string)`

SetLabel sets Label field to given value.

### HasLabel

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasLabel() bool`

HasLabel returns a boolean if a field has been set.

### GetKind

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasKind() bool`

HasKind returns a boolean if a field has been set.

### GetTag

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetMetrics

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetMetrics() []string`

GetMetrics returns the Metrics field if non-nil, zero value otherwise.

### GetMetricsOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetMetricsOk() (*[]string, bool)`

GetMetricsOk returns a tuple with the Metrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetrics

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetMetrics(v []string)`

SetMetrics sets Metrics field to given value.

### HasMetrics

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasMetrics() bool`

HasMetrics returns a boolean if a field has been set.

### GetPreferred

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetPreferred() bool`

GetPreferred returns the Preferred field if non-nil, zero value otherwise.

### GetPreferredOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetPreferredOk() (*bool, bool)`

GetPreferredOk returns a tuple with the Preferred field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreferred

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetPreferred(v bool)`

SetPreferred sets Preferred field to given value.

### HasPreferred

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasPreferred() bool`

HasPreferred returns a boolean if a field has been set.

### GetMatchCount

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetMatchCount() int32`

GetMatchCount returns the MatchCount field if non-nil, zero value otherwise.

### GetMatchCountOk

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) GetMatchCountOk() (*int32, bool)`

GetMatchCountOk returns a tuple with the MatchCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchCount

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) SetMatchCount(v int32)`

SetMatchCount sets MatchCount field to given value.

### HasMatchCount

`func (o *GetCompositionABGoalTargetsAnswerDataTargetsInner) HasMatchCount() bool`

HasMatchCount returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


