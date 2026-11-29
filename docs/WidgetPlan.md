# WidgetPlan

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Title** | **string** | One line for the whole plan (\&quot;Building a countdown with confetti\&quot;). | 
**Tasks** | [**[]WidgetPlanTask**](WidgetPlanTask.md) |  | 
**Decisions** | [**WidgetPlanDecisions**](WidgetPlanDecisions.md) |  | 
**Completed** | **int32** | How many steps are &#x60;done&#x60;. | 
**ActiveIndex** | **NullableInt32** | The index in &#x60;tasks&#x60; of the step in progress, or null when none is. | 

## Methods

### NewWidgetPlan

`func NewWidgetPlan(title string, tasks []WidgetPlanTask, decisions WidgetPlanDecisions, completed int32, activeIndex NullableInt32, ) *WidgetPlan`

NewWidgetPlan instantiates a new WidgetPlan object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetPlanWithDefaults

`func NewWidgetPlanWithDefaults() *WidgetPlan`

NewWidgetPlanWithDefaults instantiates a new WidgetPlan object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTitle

`func (o *WidgetPlan) GetTitle() string`

GetTitle returns the Title field if non-nil, zero value otherwise.

### GetTitleOk

`func (o *WidgetPlan) GetTitleOk() (*string, bool)`

GetTitleOk returns a tuple with the Title field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTitle

`func (o *WidgetPlan) SetTitle(v string)`

SetTitle sets Title field to given value.


### GetTasks

`func (o *WidgetPlan) GetTasks() []WidgetPlanTask`

GetTasks returns the Tasks field if non-nil, zero value otherwise.

### GetTasksOk

`func (o *WidgetPlan) GetTasksOk() (*[]WidgetPlanTask, bool)`

GetTasksOk returns a tuple with the Tasks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTasks

`func (o *WidgetPlan) SetTasks(v []WidgetPlanTask)`

SetTasks sets Tasks field to given value.


### GetDecisions

`func (o *WidgetPlan) GetDecisions() WidgetPlanDecisions`

GetDecisions returns the Decisions field if non-nil, zero value otherwise.

### GetDecisionsOk

`func (o *WidgetPlan) GetDecisionsOk() (*WidgetPlanDecisions, bool)`

GetDecisionsOk returns a tuple with the Decisions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecisions

`func (o *WidgetPlan) SetDecisions(v WidgetPlanDecisions)`

SetDecisions sets Decisions field to given value.


### GetCompleted

`func (o *WidgetPlan) GetCompleted() int32`

GetCompleted returns the Completed field if non-nil, zero value otherwise.

### GetCompletedOk

`func (o *WidgetPlan) GetCompletedOk() (*int32, bool)`

GetCompletedOk returns a tuple with the Completed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompleted

`func (o *WidgetPlan) SetCompleted(v int32)`

SetCompleted sets Completed field to given value.


### GetActiveIndex

`func (o *WidgetPlan) GetActiveIndex() int32`

GetActiveIndex returns the ActiveIndex field if non-nil, zero value otherwise.

### GetActiveIndexOk

`func (o *WidgetPlan) GetActiveIndexOk() (*int32, bool)`

GetActiveIndexOk returns a tuple with the ActiveIndex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActiveIndex

`func (o *WidgetPlan) SetActiveIndex(v int32)`

SetActiveIndex sets ActiveIndex field to given value.


### SetActiveIndexNil

`func (o *WidgetPlan) SetActiveIndexNil(b bool)`

 SetActiveIndexNil sets the value for ActiveIndex to be an explicit nil

### UnsetActiveIndex
`func (o *WidgetPlan) UnsetActiveIndex()`

UnsetActiveIndex ensures that no value is present for ActiveIndex, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


