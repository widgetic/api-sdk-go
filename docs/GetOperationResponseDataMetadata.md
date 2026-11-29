# GetOperationResponseDataMetadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Plan** | Pointer to [**NullableWidgetPlan**](WidgetPlan.md) | The plan of a code generation, published when it is made and again each time a step changes (&#x60;pending&#x60;, &#x60;in_progress&#x60;, &#x60;done&#x60;, &#x60;failed&#x60;). &#x60;null&#x60; when the build was called off, so the client hides the plan it showed.  | [optional] 
**Outcome** | Pointer to **string** | &#x60;needs_answers&#x60; on a code generation that completed by asking questions: nothing was built, the credit was returned, and the card is in &#x60;clarification&#x60;. Absent on every other outcome.  | [optional] 
**Clarification** | Pointer to [**WidgetClarification**](WidgetClarification.md) | The card of questions, present with &#x60;outcome&#x60; &#x60;needs_answers&#x60;. | [optional] 
**NextSteps** | Pointer to [**[]WidgetNextStep**](WidgetNextStep.md) | Suggested next improvements of a completed code generation, the recommended one first. Absent when none were made in time or the build was not kept.  | [optional] 
**CodeChanges** | Pointer to [**WidgetCodeChanges**](WidgetCodeChanges.md) | What a completed code generation changed in the widget&#39;s files, per file as unified hunks, for a client that declared &#x60;clientCapabilities.codeChanges&#x60;. Absent when the build was not kept, when it was the first message of a conversation (it replaces what the repository held, so there is nothing to compare), or when nothing a person could see changed.  | [optional] 
**StartedBy** | Pointer to **string** | &#x60;agent&#x60; on a code generation that an agent began (the Widgetic assistant, or an MCP client through &#x60;create_widget&#x60;, &#x60;replicate_widget&#x60; or &#x60;revise_widget&#x60;): nobody pressed a button for it, so an editor that shows the widget can say who is building and offer to take over. Absent on a generation the person began in the editor.  | [optional] 

## Methods

### NewGetOperationResponseDataMetadata

`func NewGetOperationResponseDataMetadata() *GetOperationResponseDataMetadata`

NewGetOperationResponseDataMetadata instantiates a new GetOperationResponseDataMetadata object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetOperationResponseDataMetadataWithDefaults

`func NewGetOperationResponseDataMetadataWithDefaults() *GetOperationResponseDataMetadata`

NewGetOperationResponseDataMetadataWithDefaults instantiates a new GetOperationResponseDataMetadata object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPlan

`func (o *GetOperationResponseDataMetadata) GetPlan() WidgetPlan`

GetPlan returns the Plan field if non-nil, zero value otherwise.

### GetPlanOk

`func (o *GetOperationResponseDataMetadata) GetPlanOk() (*WidgetPlan, bool)`

GetPlanOk returns a tuple with the Plan field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPlan

`func (o *GetOperationResponseDataMetadata) SetPlan(v WidgetPlan)`

SetPlan sets Plan field to given value.

### HasPlan

`func (o *GetOperationResponseDataMetadata) HasPlan() bool`

HasPlan returns a boolean if a field has been set.

### SetPlanNil

`func (o *GetOperationResponseDataMetadata) SetPlanNil(b bool)`

 SetPlanNil sets the value for Plan to be an explicit nil

### UnsetPlan
`func (o *GetOperationResponseDataMetadata) UnsetPlan()`

UnsetPlan ensures that no value is present for Plan, not even an explicit nil
### GetOutcome

`func (o *GetOperationResponseDataMetadata) GetOutcome() string`

GetOutcome returns the Outcome field if non-nil, zero value otherwise.

### GetOutcomeOk

`func (o *GetOperationResponseDataMetadata) GetOutcomeOk() (*string, bool)`

GetOutcomeOk returns a tuple with the Outcome field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutcome

`func (o *GetOperationResponseDataMetadata) SetOutcome(v string)`

SetOutcome sets Outcome field to given value.

### HasOutcome

`func (o *GetOperationResponseDataMetadata) HasOutcome() bool`

HasOutcome returns a boolean if a field has been set.

### GetClarification

`func (o *GetOperationResponseDataMetadata) GetClarification() WidgetClarification`

GetClarification returns the Clarification field if non-nil, zero value otherwise.

### GetClarificationOk

`func (o *GetOperationResponseDataMetadata) GetClarificationOk() (*WidgetClarification, bool)`

GetClarificationOk returns a tuple with the Clarification field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClarification

`func (o *GetOperationResponseDataMetadata) SetClarification(v WidgetClarification)`

SetClarification sets Clarification field to given value.

### HasClarification

`func (o *GetOperationResponseDataMetadata) HasClarification() bool`

HasClarification returns a boolean if a field has been set.

### GetNextSteps

`func (o *GetOperationResponseDataMetadata) GetNextSteps() []WidgetNextStep`

GetNextSteps returns the NextSteps field if non-nil, zero value otherwise.

### GetNextStepsOk

`func (o *GetOperationResponseDataMetadata) GetNextStepsOk() (*[]WidgetNextStep, bool)`

GetNextStepsOk returns a tuple with the NextSteps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextSteps

`func (o *GetOperationResponseDataMetadata) SetNextSteps(v []WidgetNextStep)`

SetNextSteps sets NextSteps field to given value.

### HasNextSteps

`func (o *GetOperationResponseDataMetadata) HasNextSteps() bool`

HasNextSteps returns a boolean if a field has been set.

### GetCodeChanges

`func (o *GetOperationResponseDataMetadata) GetCodeChanges() WidgetCodeChanges`

GetCodeChanges returns the CodeChanges field if non-nil, zero value otherwise.

### GetCodeChangesOk

`func (o *GetOperationResponseDataMetadata) GetCodeChangesOk() (*WidgetCodeChanges, bool)`

GetCodeChangesOk returns a tuple with the CodeChanges field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCodeChanges

`func (o *GetOperationResponseDataMetadata) SetCodeChanges(v WidgetCodeChanges)`

SetCodeChanges sets CodeChanges field to given value.

### HasCodeChanges

`func (o *GetOperationResponseDataMetadata) HasCodeChanges() bool`

HasCodeChanges returns a boolean if a field has been set.

### GetStartedBy

`func (o *GetOperationResponseDataMetadata) GetStartedBy() string`

GetStartedBy returns the StartedBy field if non-nil, zero value otherwise.

### GetStartedByOk

`func (o *GetOperationResponseDataMetadata) GetStartedByOk() (*string, bool)`

GetStartedByOk returns a tuple with the StartedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartedBy

`func (o *GetOperationResponseDataMetadata) SetStartedBy(v string)`

SetStartedBy sets StartedBy field to given value.

### HasStartedBy

`func (o *GetOperationResponseDataMetadata) HasStartedBy() bool`

HasStartedBy returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


