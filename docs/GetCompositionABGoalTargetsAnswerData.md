# GetCompositionABGoalTargetsAnswerData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CompositionId** | Pointer to **string** |  | [optional] 
**Complete** | Pointer to **bool** | Always false for now; elements built while the widget runs are not listed | [optional] 
**Note** | Pointer to **string** | Why the list is empty or limited | [optional] 
**Goals** | Pointer to [**[]GetCompositionABGoalTargetsAnswerDataGoalsInner**](GetCompositionABGoalTargetsAnswerDataGoalsInner.md) | The goals this widget can be measured on, decided when its published version was generated (from its source, so it covers elements the widget builds while it runs). Only goals the platform counts by itself are declared. &#x60;null&#x60; means the version declared nothing (a widget generated before goals were declared, or one with nothing to press, submit or play): offer the goals from &#x60;GET /metrics/available&#x60; as before. Not narrowed by &#x60;metric&#x60;. | [optional] 
**Targets** | Pointer to [**[]GetCompositionABGoalTargetsAnswerDataTargetsInner**](GetCompositionABGoalTargetsAnswerDataTargetsInner.md) |  | [optional] 

## Methods

### NewGetCompositionABGoalTargetsAnswerData

`func NewGetCompositionABGoalTargetsAnswerData() *GetCompositionABGoalTargetsAnswerData`

NewGetCompositionABGoalTargetsAnswerData instantiates a new GetCompositionABGoalTargetsAnswerData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetCompositionABGoalTargetsAnswerDataWithDefaults

`func NewGetCompositionABGoalTargetsAnswerDataWithDefaults() *GetCompositionABGoalTargetsAnswerData`

NewGetCompositionABGoalTargetsAnswerDataWithDefaults instantiates a new GetCompositionABGoalTargetsAnswerData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompositionId

`func (o *GetCompositionABGoalTargetsAnswerData) GetCompositionId() string`

GetCompositionId returns the CompositionId field if non-nil, zero value otherwise.

### GetCompositionIdOk

`func (o *GetCompositionABGoalTargetsAnswerData) GetCompositionIdOk() (*string, bool)`

GetCompositionIdOk returns a tuple with the CompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompositionId

`func (o *GetCompositionABGoalTargetsAnswerData) SetCompositionId(v string)`

SetCompositionId sets CompositionId field to given value.

### HasCompositionId

`func (o *GetCompositionABGoalTargetsAnswerData) HasCompositionId() bool`

HasCompositionId returns a boolean if a field has been set.

### GetComplete

`func (o *GetCompositionABGoalTargetsAnswerData) GetComplete() bool`

GetComplete returns the Complete field if non-nil, zero value otherwise.

### GetCompleteOk

`func (o *GetCompositionABGoalTargetsAnswerData) GetCompleteOk() (*bool, bool)`

GetCompleteOk returns a tuple with the Complete field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComplete

`func (o *GetCompositionABGoalTargetsAnswerData) SetComplete(v bool)`

SetComplete sets Complete field to given value.

### HasComplete

`func (o *GetCompositionABGoalTargetsAnswerData) HasComplete() bool`

HasComplete returns a boolean if a field has been set.

### GetNote

`func (o *GetCompositionABGoalTargetsAnswerData) GetNote() string`

GetNote returns the Note field if non-nil, zero value otherwise.

### GetNoteOk

`func (o *GetCompositionABGoalTargetsAnswerData) GetNoteOk() (*string, bool)`

GetNoteOk returns a tuple with the Note field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNote

`func (o *GetCompositionABGoalTargetsAnswerData) SetNote(v string)`

SetNote sets Note field to given value.

### HasNote

`func (o *GetCompositionABGoalTargetsAnswerData) HasNote() bool`

HasNote returns a boolean if a field has been set.

### GetGoals

`func (o *GetCompositionABGoalTargetsAnswerData) GetGoals() []GetCompositionABGoalTargetsAnswerDataGoalsInner`

GetGoals returns the Goals field if non-nil, zero value otherwise.

### GetGoalsOk

`func (o *GetCompositionABGoalTargetsAnswerData) GetGoalsOk() (*[]GetCompositionABGoalTargetsAnswerDataGoalsInner, bool)`

GetGoalsOk returns a tuple with the Goals field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGoals

`func (o *GetCompositionABGoalTargetsAnswerData) SetGoals(v []GetCompositionABGoalTargetsAnswerDataGoalsInner)`

SetGoals sets Goals field to given value.

### HasGoals

`func (o *GetCompositionABGoalTargetsAnswerData) HasGoals() bool`

HasGoals returns a boolean if a field has been set.

### SetGoalsNil

`func (o *GetCompositionABGoalTargetsAnswerData) SetGoalsNil(b bool)`

 SetGoalsNil sets the value for Goals to be an explicit nil

### UnsetGoals
`func (o *GetCompositionABGoalTargetsAnswerData) UnsetGoals()`

UnsetGoals ensures that no value is present for Goals, not even an explicit nil
### GetTargets

`func (o *GetCompositionABGoalTargetsAnswerData) GetTargets() []GetCompositionABGoalTargetsAnswerDataTargetsInner`

GetTargets returns the Targets field if non-nil, zero value otherwise.

### GetTargetsOk

`func (o *GetCompositionABGoalTargetsAnswerData) GetTargetsOk() (*[]GetCompositionABGoalTargetsAnswerDataTargetsInner, bool)`

GetTargetsOk returns a tuple with the Targets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTargets

`func (o *GetCompositionABGoalTargetsAnswerData) SetTargets(v []GetCompositionABGoalTargetsAnswerDataTargetsInner)`

SetTargets sets Targets field to given value.

### HasTargets

`func (o *GetCompositionABGoalTargetsAnswerData) HasTargets() bool`

HasTargets returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


