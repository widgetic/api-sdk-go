# CreateABTestRequestVariantsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Name of the variant (e.g., &#39;Control&#39;, &#39;Variant A&#39;) | 
**Description** | Pointer to **string** | Optional description for the variant | [optional] 
**CompositionId** | **string** | The composition to use for this variant | 
**TrafficPercentage** | **float32** | Percentage of traffic for this variant. The shares of all versions add up to 100. | 
**GoalTarget** | Pointer to **string** | The element inside this version&#39;s widget that counts as the goal, as a CSS selector for one element (for example &#x60;[data-widgetic-goal&#x3D;\&quot;cta\&quot;]&#x60; or &#x60;#subscribe&#x60;). Leave it out to count the goal anywhere in the widget. Only goals that support an element (see &#x60;GET /metrics/available&#x60;) take one. Use &#x60;GET /workspaces/{workspaceId}/compositions/{id}/ab-goal-targets&#x60; to list the candidates. | [optional] 

## Methods

### NewCreateABTestRequestVariantsInner

`func NewCreateABTestRequestVariantsInner(name string, compositionId string, trafficPercentage float32, ) *CreateABTestRequestVariantsInner`

NewCreateABTestRequestVariantsInner instantiates a new CreateABTestRequestVariantsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateABTestRequestVariantsInnerWithDefaults

`func NewCreateABTestRequestVariantsInnerWithDefaults() *CreateABTestRequestVariantsInner`

NewCreateABTestRequestVariantsInnerWithDefaults instantiates a new CreateABTestRequestVariantsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateABTestRequestVariantsInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateABTestRequestVariantsInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateABTestRequestVariantsInner) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *CreateABTestRequestVariantsInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateABTestRequestVariantsInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateABTestRequestVariantsInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateABTestRequestVariantsInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetCompositionId

`func (o *CreateABTestRequestVariantsInner) GetCompositionId() string`

GetCompositionId returns the CompositionId field if non-nil, zero value otherwise.

### GetCompositionIdOk

`func (o *CreateABTestRequestVariantsInner) GetCompositionIdOk() (*string, bool)`

GetCompositionIdOk returns a tuple with the CompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompositionId

`func (o *CreateABTestRequestVariantsInner) SetCompositionId(v string)`

SetCompositionId sets CompositionId field to given value.


### GetTrafficPercentage

`func (o *CreateABTestRequestVariantsInner) GetTrafficPercentage() float32`

GetTrafficPercentage returns the TrafficPercentage field if non-nil, zero value otherwise.

### GetTrafficPercentageOk

`func (o *CreateABTestRequestVariantsInner) GetTrafficPercentageOk() (*float32, bool)`

GetTrafficPercentageOk returns a tuple with the TrafficPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficPercentage

`func (o *CreateABTestRequestVariantsInner) SetTrafficPercentage(v float32)`

SetTrafficPercentage sets TrafficPercentage field to given value.


### GetGoalTarget

`func (o *CreateABTestRequestVariantsInner) GetGoalTarget() string`

GetGoalTarget returns the GoalTarget field if non-nil, zero value otherwise.

### GetGoalTargetOk

`func (o *CreateABTestRequestVariantsInner) GetGoalTargetOk() (*string, bool)`

GetGoalTargetOk returns a tuple with the GoalTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGoalTarget

`func (o *CreateABTestRequestVariantsInner) SetGoalTarget(v string)`

SetGoalTarget sets GoalTarget field to given value.

### HasGoalTarget

`func (o *CreateABTestRequestVariantsInner) HasGoalTarget() bool`

HasGoalTarget returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


