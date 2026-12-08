# UpdateABTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Revision** | Pointer to **int32** | The revision the caller last read. When it is no longer current the request is refused with 409 and &#x60;details.reason&#x60; &#x60;revision_changed&#x60;. Omit it to keep last-write-wins behaviour. | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** | The state to move the test to. A draft can only start (running). A running test can be paused, completed or graduated, and a paused test can resume (running), be completed or be graduated. A completed or graduated test has ended and stays ended. Naming the state the test is already in changes nothing. A test graduates to one of its versions, so to graduate a test stop it and name the winning version instead. | [optional] 
**SuccessMetrics** | Pointer to **[]string** | Metrics to track. Can only be changed while the test is a draft; must include the primary metric. | [optional] 
**PrimaryMetric** | Pointer to **string** | The goal the test measures. Can only be changed while the test is a draft. | [optional] 
**Variants** | Pointer to [**[]UpdateABTestRequestVariantsInner**](UpdateABTestRequestVariantsInner.md) | The goal element of each version, matched to an existing version by &#x60;id&#x60;. Can only be changed while the test is a draft: once a test has started its goal and elements are fixed, so the counts stay comparable. | [optional] 
**ConfidenceLevel** | Pointer to **float32** |  | [optional] 
**MinSampleSize** | Pointer to **int32** |  | [optional] 
**AutoGraduate** | Pointer to **bool** |  | [optional] 
**GraduationThreshold** | Pointer to **float32** |  | [optional] 
**StartDate** | Pointer to **time.Time** |  | [optional] 
**EndDate** | Pointer to **time.Time** |  | [optional] 
**DurationDays** | Pointer to **int32** |  | [optional] 

## Methods

### NewUpdateABTestRequest

`func NewUpdateABTestRequest() *UpdateABTestRequest`

NewUpdateABTestRequest instantiates a new UpdateABTestRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateABTestRequestWithDefaults

`func NewUpdateABTestRequestWithDefaults() *UpdateABTestRequest`

NewUpdateABTestRequestWithDefaults instantiates a new UpdateABTestRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRevision

`func (o *UpdateABTestRequest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *UpdateABTestRequest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *UpdateABTestRequest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *UpdateABTestRequest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.

### GetName

`func (o *UpdateABTestRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *UpdateABTestRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *UpdateABTestRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *UpdateABTestRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *UpdateABTestRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *UpdateABTestRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *UpdateABTestRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *UpdateABTestRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *UpdateABTestRequest) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *UpdateABTestRequest) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *UpdateABTestRequest) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *UpdateABTestRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSuccessMetrics

`func (o *UpdateABTestRequest) GetSuccessMetrics() []string`

GetSuccessMetrics returns the SuccessMetrics field if non-nil, zero value otherwise.

### GetSuccessMetricsOk

`func (o *UpdateABTestRequest) GetSuccessMetricsOk() (*[]string, bool)`

GetSuccessMetricsOk returns a tuple with the SuccessMetrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessMetrics

`func (o *UpdateABTestRequest) SetSuccessMetrics(v []string)`

SetSuccessMetrics sets SuccessMetrics field to given value.

### HasSuccessMetrics

`func (o *UpdateABTestRequest) HasSuccessMetrics() bool`

HasSuccessMetrics returns a boolean if a field has been set.

### GetPrimaryMetric

`func (o *UpdateABTestRequest) GetPrimaryMetric() string`

GetPrimaryMetric returns the PrimaryMetric field if non-nil, zero value otherwise.

### GetPrimaryMetricOk

`func (o *UpdateABTestRequest) GetPrimaryMetricOk() (*string, bool)`

GetPrimaryMetricOk returns a tuple with the PrimaryMetric field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryMetric

`func (o *UpdateABTestRequest) SetPrimaryMetric(v string)`

SetPrimaryMetric sets PrimaryMetric field to given value.

### HasPrimaryMetric

`func (o *UpdateABTestRequest) HasPrimaryMetric() bool`

HasPrimaryMetric returns a boolean if a field has been set.

### GetVariants

`func (o *UpdateABTestRequest) GetVariants() []UpdateABTestRequestVariantsInner`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *UpdateABTestRequest) GetVariantsOk() (*[]UpdateABTestRequestVariantsInner, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *UpdateABTestRequest) SetVariants(v []UpdateABTestRequestVariantsInner)`

SetVariants sets Variants field to given value.

### HasVariants

`func (o *UpdateABTestRequest) HasVariants() bool`

HasVariants returns a boolean if a field has been set.

### GetConfidenceLevel

`func (o *UpdateABTestRequest) GetConfidenceLevel() float32`

GetConfidenceLevel returns the ConfidenceLevel field if non-nil, zero value otherwise.

### GetConfidenceLevelOk

`func (o *UpdateABTestRequest) GetConfidenceLevelOk() (*float32, bool)`

GetConfidenceLevelOk returns a tuple with the ConfidenceLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidenceLevel

`func (o *UpdateABTestRequest) SetConfidenceLevel(v float32)`

SetConfidenceLevel sets ConfidenceLevel field to given value.

### HasConfidenceLevel

`func (o *UpdateABTestRequest) HasConfidenceLevel() bool`

HasConfidenceLevel returns a boolean if a field has been set.

### GetMinSampleSize

`func (o *UpdateABTestRequest) GetMinSampleSize() int32`

GetMinSampleSize returns the MinSampleSize field if non-nil, zero value otherwise.

### GetMinSampleSizeOk

`func (o *UpdateABTestRequest) GetMinSampleSizeOk() (*int32, bool)`

GetMinSampleSizeOk returns a tuple with the MinSampleSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSampleSize

`func (o *UpdateABTestRequest) SetMinSampleSize(v int32)`

SetMinSampleSize sets MinSampleSize field to given value.

### HasMinSampleSize

`func (o *UpdateABTestRequest) HasMinSampleSize() bool`

HasMinSampleSize returns a boolean if a field has been set.

### GetAutoGraduate

`func (o *UpdateABTestRequest) GetAutoGraduate() bool`

GetAutoGraduate returns the AutoGraduate field if non-nil, zero value otherwise.

### GetAutoGraduateOk

`func (o *UpdateABTestRequest) GetAutoGraduateOk() (*bool, bool)`

GetAutoGraduateOk returns a tuple with the AutoGraduate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoGraduate

`func (o *UpdateABTestRequest) SetAutoGraduate(v bool)`

SetAutoGraduate sets AutoGraduate field to given value.

### HasAutoGraduate

`func (o *UpdateABTestRequest) HasAutoGraduate() bool`

HasAutoGraduate returns a boolean if a field has been set.

### GetGraduationThreshold

`func (o *UpdateABTestRequest) GetGraduationThreshold() float32`

GetGraduationThreshold returns the GraduationThreshold field if non-nil, zero value otherwise.

### GetGraduationThresholdOk

`func (o *UpdateABTestRequest) GetGraduationThresholdOk() (*float32, bool)`

GetGraduationThresholdOk returns a tuple with the GraduationThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraduationThreshold

`func (o *UpdateABTestRequest) SetGraduationThreshold(v float32)`

SetGraduationThreshold sets GraduationThreshold field to given value.

### HasGraduationThreshold

`func (o *UpdateABTestRequest) HasGraduationThreshold() bool`

HasGraduationThreshold returns a boolean if a field has been set.

### GetStartDate

`func (o *UpdateABTestRequest) GetStartDate() time.Time`

GetStartDate returns the StartDate field if non-nil, zero value otherwise.

### GetStartDateOk

`func (o *UpdateABTestRequest) GetStartDateOk() (*time.Time, bool)`

GetStartDateOk returns a tuple with the StartDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartDate

`func (o *UpdateABTestRequest) SetStartDate(v time.Time)`

SetStartDate sets StartDate field to given value.

### HasStartDate

`func (o *UpdateABTestRequest) HasStartDate() bool`

HasStartDate returns a boolean if a field has been set.

### GetEndDate

`func (o *UpdateABTestRequest) GetEndDate() time.Time`

GetEndDate returns the EndDate field if non-nil, zero value otherwise.

### GetEndDateOk

`func (o *UpdateABTestRequest) GetEndDateOk() (*time.Time, bool)`

GetEndDateOk returns a tuple with the EndDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndDate

`func (o *UpdateABTestRequest) SetEndDate(v time.Time)`

SetEndDate sets EndDate field to given value.

### HasEndDate

`func (o *UpdateABTestRequest) HasEndDate() bool`

HasEndDate returns a boolean if a field has been set.

### GetDurationDays

`func (o *UpdateABTestRequest) GetDurationDays() int32`

GetDurationDays returns the DurationDays field if non-nil, zero value otherwise.

### GetDurationDaysOk

`func (o *UpdateABTestRequest) GetDurationDaysOk() (*int32, bool)`

GetDurationDaysOk returns a tuple with the DurationDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationDays

`func (o *UpdateABTestRequest) SetDurationDays(v int32)`

SetDurationDays sets DurationDays field to given value.

### HasDurationDays

`func (o *UpdateABTestRequest) HasDurationDays() bool`

HasDurationDays returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


