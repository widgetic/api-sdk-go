# ValidateWorkspaceGoalTrackingRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Variants** | [**[]ValidateWorkspaceGoalTrackingRequestVariantsInner**](ValidateWorkspaceGoalTrackingRequestVariantsInner.md) | Array of variants to validate | 
**SuccessMetrics** | **[]string** | Success metrics to validate tracking for | 

## Methods

### NewValidateWorkspaceGoalTrackingRequest

`func NewValidateWorkspaceGoalTrackingRequest(variants []ValidateWorkspaceGoalTrackingRequestVariantsInner, successMetrics []string, ) *ValidateWorkspaceGoalTrackingRequest`

NewValidateWorkspaceGoalTrackingRequest instantiates a new ValidateWorkspaceGoalTrackingRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidateWorkspaceGoalTrackingRequestWithDefaults

`func NewValidateWorkspaceGoalTrackingRequestWithDefaults() *ValidateWorkspaceGoalTrackingRequest`

NewValidateWorkspaceGoalTrackingRequestWithDefaults instantiates a new ValidateWorkspaceGoalTrackingRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVariants

`func (o *ValidateWorkspaceGoalTrackingRequest) GetVariants() []ValidateWorkspaceGoalTrackingRequestVariantsInner`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *ValidateWorkspaceGoalTrackingRequest) GetVariantsOk() (*[]ValidateWorkspaceGoalTrackingRequestVariantsInner, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *ValidateWorkspaceGoalTrackingRequest) SetVariants(v []ValidateWorkspaceGoalTrackingRequestVariantsInner)`

SetVariants sets Variants field to given value.


### GetSuccessMetrics

`func (o *ValidateWorkspaceGoalTrackingRequest) GetSuccessMetrics() []string`

GetSuccessMetrics returns the SuccessMetrics field if non-nil, zero value otherwise.

### GetSuccessMetricsOk

`func (o *ValidateWorkspaceGoalTrackingRequest) GetSuccessMetricsOk() (*[]string, bool)`

GetSuccessMetricsOk returns a tuple with the SuccessMetrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessMetrics

`func (o *ValidateWorkspaceGoalTrackingRequest) SetSuccessMetrics(v []string)`

SetSuccessMetrics sets SuccessMetrics field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


