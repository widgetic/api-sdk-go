# UpdateABTestRequestVariantsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**GoalTarget** | Pointer to **NullableString** | The element that counts as the goal (a CSS selector), or null to count the goal anywhere in the widget | [optional] 

## Methods

### NewUpdateABTestRequestVariantsInner

`func NewUpdateABTestRequestVariantsInner(id string, ) *UpdateABTestRequestVariantsInner`

NewUpdateABTestRequestVariantsInner instantiates a new UpdateABTestRequestVariantsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateABTestRequestVariantsInnerWithDefaults

`func NewUpdateABTestRequestVariantsInnerWithDefaults() *UpdateABTestRequestVariantsInner`

NewUpdateABTestRequestVariantsInnerWithDefaults instantiates a new UpdateABTestRequestVariantsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *UpdateABTestRequestVariantsInner) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *UpdateABTestRequestVariantsInner) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *UpdateABTestRequestVariantsInner) SetId(v string)`

SetId sets Id field to given value.


### GetGoalTarget

`func (o *UpdateABTestRequestVariantsInner) GetGoalTarget() string`

GetGoalTarget returns the GoalTarget field if non-nil, zero value otherwise.

### GetGoalTargetOk

`func (o *UpdateABTestRequestVariantsInner) GetGoalTargetOk() (*string, bool)`

GetGoalTargetOk returns a tuple with the GoalTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGoalTarget

`func (o *UpdateABTestRequestVariantsInner) SetGoalTarget(v string)`

SetGoalTarget sets GoalTarget field to given value.

### HasGoalTarget

`func (o *UpdateABTestRequestVariantsInner) HasGoalTarget() bool`

HasGoalTarget returns a boolean if a field has been set.

### SetGoalTargetNil

`func (o *UpdateABTestRequestVariantsInner) SetGoalTargetNil(b bool)`

 SetGoalTargetNil sets the value for GoalTarget to be an explicit nil

### UnsetGoalTarget
`func (o *UpdateABTestRequestVariantsInner) UnsetGoalTarget()`

UnsetGoalTarget ensures that no value is present for GoalTarget, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


