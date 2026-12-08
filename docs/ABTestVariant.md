# ABTestVariant

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for the variant | [optional] 
**AbTestId** | Pointer to **string** | ID of the parent A/B test | [optional] 
**CompositionId** | Pointer to **string** | ID of the composition this variant uses | [optional] 
**Name** | Pointer to **string** | Display name for the variant | [optional] 
**Description** | Pointer to **string** | Optional description of the variant | [optional] 
**TrafficPercentage** | Pointer to **float32** | Percentage of traffic allocated to this variant | [optional] 
**GoalTarget** | Pointer to **NullableString** | The element inside this version&#39;s widget that counts as the goal (a CSS selector), or null when the goal counts anywhere in the widget | [optional] 
**EmbedCode** | Pointer to **string** | Generated embed code for this variant | [optional] 
**TotalImpressions** | Pointer to **int32** | Total number of impressions recorded | [optional] 
**TotalConversions** | Pointer to **int32** | Total number of conversions recorded | [optional] 
**ConversionRate** | Pointer to **float32** | Calculated conversion rate | [optional] 
**CreatedAt** | Pointer to **time.Time** | When the variant was created | [optional] 
**UpdatedAt** | Pointer to **time.Time** | When the variant was last updated | [optional] 

## Methods

### NewABTestVariant

`func NewABTestVariant() *ABTestVariant`

NewABTestVariant instantiates a new ABTestVariant object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestVariantWithDefaults

`func NewABTestVariantWithDefaults() *ABTestVariant`

NewABTestVariantWithDefaults instantiates a new ABTestVariant object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ABTestVariant) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ABTestVariant) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ABTestVariant) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ABTestVariant) HasId() bool`

HasId returns a boolean if a field has been set.

### GetAbTestId

`func (o *ABTestVariant) GetAbTestId() string`

GetAbTestId returns the AbTestId field if non-nil, zero value otherwise.

### GetAbTestIdOk

`func (o *ABTestVariant) GetAbTestIdOk() (*string, bool)`

GetAbTestIdOk returns a tuple with the AbTestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbTestId

`func (o *ABTestVariant) SetAbTestId(v string)`

SetAbTestId sets AbTestId field to given value.

### HasAbTestId

`func (o *ABTestVariant) HasAbTestId() bool`

HasAbTestId returns a boolean if a field has been set.

### GetCompositionId

`func (o *ABTestVariant) GetCompositionId() string`

GetCompositionId returns the CompositionId field if non-nil, zero value otherwise.

### GetCompositionIdOk

`func (o *ABTestVariant) GetCompositionIdOk() (*string, bool)`

GetCompositionIdOk returns a tuple with the CompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompositionId

`func (o *ABTestVariant) SetCompositionId(v string)`

SetCompositionId sets CompositionId field to given value.

### HasCompositionId

`func (o *ABTestVariant) HasCompositionId() bool`

HasCompositionId returns a boolean if a field has been set.

### GetName

`func (o *ABTestVariant) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ABTestVariant) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ABTestVariant) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ABTestVariant) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *ABTestVariant) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ABTestVariant) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ABTestVariant) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ABTestVariant) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTrafficPercentage

`func (o *ABTestVariant) GetTrafficPercentage() float32`

GetTrafficPercentage returns the TrafficPercentage field if non-nil, zero value otherwise.

### GetTrafficPercentageOk

`func (o *ABTestVariant) GetTrafficPercentageOk() (*float32, bool)`

GetTrafficPercentageOk returns a tuple with the TrafficPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTrafficPercentage

`func (o *ABTestVariant) SetTrafficPercentage(v float32)`

SetTrafficPercentage sets TrafficPercentage field to given value.

### HasTrafficPercentage

`func (o *ABTestVariant) HasTrafficPercentage() bool`

HasTrafficPercentage returns a boolean if a field has been set.

### GetGoalTarget

`func (o *ABTestVariant) GetGoalTarget() string`

GetGoalTarget returns the GoalTarget field if non-nil, zero value otherwise.

### GetGoalTargetOk

`func (o *ABTestVariant) GetGoalTargetOk() (*string, bool)`

GetGoalTargetOk returns a tuple with the GoalTarget field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGoalTarget

`func (o *ABTestVariant) SetGoalTarget(v string)`

SetGoalTarget sets GoalTarget field to given value.

### HasGoalTarget

`func (o *ABTestVariant) HasGoalTarget() bool`

HasGoalTarget returns a boolean if a field has been set.

### SetGoalTargetNil

`func (o *ABTestVariant) SetGoalTargetNil(b bool)`

 SetGoalTargetNil sets the value for GoalTarget to be an explicit nil

### UnsetGoalTarget
`func (o *ABTestVariant) UnsetGoalTarget()`

UnsetGoalTarget ensures that no value is present for GoalTarget, not even an explicit nil
### GetEmbedCode

`func (o *ABTestVariant) GetEmbedCode() string`

GetEmbedCode returns the EmbedCode field if non-nil, zero value otherwise.

### GetEmbedCodeOk

`func (o *ABTestVariant) GetEmbedCodeOk() (*string, bool)`

GetEmbedCodeOk returns a tuple with the EmbedCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedCode

`func (o *ABTestVariant) SetEmbedCode(v string)`

SetEmbedCode sets EmbedCode field to given value.

### HasEmbedCode

`func (o *ABTestVariant) HasEmbedCode() bool`

HasEmbedCode returns a boolean if a field has been set.

### GetTotalImpressions

`func (o *ABTestVariant) GetTotalImpressions() int32`

GetTotalImpressions returns the TotalImpressions field if non-nil, zero value otherwise.

### GetTotalImpressionsOk

`func (o *ABTestVariant) GetTotalImpressionsOk() (*int32, bool)`

GetTotalImpressionsOk returns a tuple with the TotalImpressions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalImpressions

`func (o *ABTestVariant) SetTotalImpressions(v int32)`

SetTotalImpressions sets TotalImpressions field to given value.

### HasTotalImpressions

`func (o *ABTestVariant) HasTotalImpressions() bool`

HasTotalImpressions returns a boolean if a field has been set.

### GetTotalConversions

`func (o *ABTestVariant) GetTotalConversions() int32`

GetTotalConversions returns the TotalConversions field if non-nil, zero value otherwise.

### GetTotalConversionsOk

`func (o *ABTestVariant) GetTotalConversionsOk() (*int32, bool)`

GetTotalConversionsOk returns a tuple with the TotalConversions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalConversions

`func (o *ABTestVariant) SetTotalConversions(v int32)`

SetTotalConversions sets TotalConversions field to given value.

### HasTotalConversions

`func (o *ABTestVariant) HasTotalConversions() bool`

HasTotalConversions returns a boolean if a field has been set.

### GetConversionRate

`func (o *ABTestVariant) GetConversionRate() float32`

GetConversionRate returns the ConversionRate field if non-nil, zero value otherwise.

### GetConversionRateOk

`func (o *ABTestVariant) GetConversionRateOk() (*float32, bool)`

GetConversionRateOk returns a tuple with the ConversionRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversionRate

`func (o *ABTestVariant) SetConversionRate(v float32)`

SetConversionRate sets ConversionRate field to given value.

### HasConversionRate

`func (o *ABTestVariant) HasConversionRate() bool`

HasConversionRate returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ABTestVariant) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ABTestVariant) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ABTestVariant) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ABTestVariant) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ABTestVariant) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ABTestVariant) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ABTestVariant) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ABTestVariant) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


