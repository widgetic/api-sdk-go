# CreateABTestRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Display name for the A/B test | 
**Description** | Pointer to **string** | Optional description of what the test is measuring | [optional] 
**ProjectId** | Pointer to **string** | The project to file the test in. Left out, the test goes in the project of the compositions its versions show, which must all be in one project (a version from another project is refused with 400 and &#x60;PROJECT_MISMATCH&#x60;). The caller must be able to edit that project: 403 &#x60;PROJECT_READ_ONLY&#x60; when they can only look, 404 &#x60;PROJECT_NOT_FOUND&#x60; when they are not part of it or it is in another workspace.  | [optional] 
**WorkspaceType** | Pointer to **string** | Workspace type, always organization; it may be left out (the workspace is the one in the path) | [optional] 
**Variants** | [**[]CreateABTestRequestVariantsInner**](CreateABTestRequestVariantsInner.md) | The versions compared, two to four. Each version shows its own composition. | 
**SuccessMetrics** | Pointer to **[]string** | Metrics to track. Must include the primary metric. | [optional] 
**PrimaryMetric** | **string** | The one goal the test measures and the winner is decided on: the only conversion that counts. One of the goals &#x60;GET /metrics/available&#x60; lists as available. | 
**ConfidenceLevel** | Pointer to **float32** |  | [optional] [default to 0.95]
**MinSampleSize** | Pointer to **int32** |  | [optional] [default to 1000]
**AutoGraduate** | Pointer to **bool** |  | [optional] [default to true]
**GraduationThreshold** | Pointer to **float32** |  | [optional] [default to 0.95]
**StartDate** | Pointer to **time.Time** |  | [optional] 
**EndDate** | Pointer to **time.Time** |  | [optional] 
**DurationDays** | Pointer to **int32** |  | [optional] 

## Methods

### NewCreateABTestRequest

`func NewCreateABTestRequest(name string, variants []CreateABTestRequestVariantsInner, primaryMetric string, ) *CreateABTestRequest`

NewCreateABTestRequest instantiates a new CreateABTestRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateABTestRequestWithDefaults

`func NewCreateABTestRequestWithDefaults() *CreateABTestRequest`

NewCreateABTestRequestWithDefaults instantiates a new CreateABTestRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateABTestRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateABTestRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateABTestRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *CreateABTestRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateABTestRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateABTestRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateABTestRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetProjectId

`func (o *CreateABTestRequest) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateABTestRequest) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateABTestRequest) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *CreateABTestRequest) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetWorkspaceType

`func (o *CreateABTestRequest) GetWorkspaceType() string`

GetWorkspaceType returns the WorkspaceType field if non-nil, zero value otherwise.

### GetWorkspaceTypeOk

`func (o *CreateABTestRequest) GetWorkspaceTypeOk() (*string, bool)`

GetWorkspaceTypeOk returns a tuple with the WorkspaceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceType

`func (o *CreateABTestRequest) SetWorkspaceType(v string)`

SetWorkspaceType sets WorkspaceType field to given value.

### HasWorkspaceType

`func (o *CreateABTestRequest) HasWorkspaceType() bool`

HasWorkspaceType returns a boolean if a field has been set.

### GetVariants

`func (o *CreateABTestRequest) GetVariants() []CreateABTestRequestVariantsInner`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *CreateABTestRequest) GetVariantsOk() (*[]CreateABTestRequestVariantsInner, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *CreateABTestRequest) SetVariants(v []CreateABTestRequestVariantsInner)`

SetVariants sets Variants field to given value.


### GetSuccessMetrics

`func (o *CreateABTestRequest) GetSuccessMetrics() []string`

GetSuccessMetrics returns the SuccessMetrics field if non-nil, zero value otherwise.

### GetSuccessMetricsOk

`func (o *CreateABTestRequest) GetSuccessMetricsOk() (*[]string, bool)`

GetSuccessMetricsOk returns a tuple with the SuccessMetrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessMetrics

`func (o *CreateABTestRequest) SetSuccessMetrics(v []string)`

SetSuccessMetrics sets SuccessMetrics field to given value.

### HasSuccessMetrics

`func (o *CreateABTestRequest) HasSuccessMetrics() bool`

HasSuccessMetrics returns a boolean if a field has been set.

### GetPrimaryMetric

`func (o *CreateABTestRequest) GetPrimaryMetric() string`

GetPrimaryMetric returns the PrimaryMetric field if non-nil, zero value otherwise.

### GetPrimaryMetricOk

`func (o *CreateABTestRequest) GetPrimaryMetricOk() (*string, bool)`

GetPrimaryMetricOk returns a tuple with the PrimaryMetric field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryMetric

`func (o *CreateABTestRequest) SetPrimaryMetric(v string)`

SetPrimaryMetric sets PrimaryMetric field to given value.


### GetConfidenceLevel

`func (o *CreateABTestRequest) GetConfidenceLevel() float32`

GetConfidenceLevel returns the ConfidenceLevel field if non-nil, zero value otherwise.

### GetConfidenceLevelOk

`func (o *CreateABTestRequest) GetConfidenceLevelOk() (*float32, bool)`

GetConfidenceLevelOk returns a tuple with the ConfidenceLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidenceLevel

`func (o *CreateABTestRequest) SetConfidenceLevel(v float32)`

SetConfidenceLevel sets ConfidenceLevel field to given value.

### HasConfidenceLevel

`func (o *CreateABTestRequest) HasConfidenceLevel() bool`

HasConfidenceLevel returns a boolean if a field has been set.

### GetMinSampleSize

`func (o *CreateABTestRequest) GetMinSampleSize() int32`

GetMinSampleSize returns the MinSampleSize field if non-nil, zero value otherwise.

### GetMinSampleSizeOk

`func (o *CreateABTestRequest) GetMinSampleSizeOk() (*int32, bool)`

GetMinSampleSizeOk returns a tuple with the MinSampleSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSampleSize

`func (o *CreateABTestRequest) SetMinSampleSize(v int32)`

SetMinSampleSize sets MinSampleSize field to given value.

### HasMinSampleSize

`func (o *CreateABTestRequest) HasMinSampleSize() bool`

HasMinSampleSize returns a boolean if a field has been set.

### GetAutoGraduate

`func (o *CreateABTestRequest) GetAutoGraduate() bool`

GetAutoGraduate returns the AutoGraduate field if non-nil, zero value otherwise.

### GetAutoGraduateOk

`func (o *CreateABTestRequest) GetAutoGraduateOk() (*bool, bool)`

GetAutoGraduateOk returns a tuple with the AutoGraduate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoGraduate

`func (o *CreateABTestRequest) SetAutoGraduate(v bool)`

SetAutoGraduate sets AutoGraduate field to given value.

### HasAutoGraduate

`func (o *CreateABTestRequest) HasAutoGraduate() bool`

HasAutoGraduate returns a boolean if a field has been set.

### GetGraduationThreshold

`func (o *CreateABTestRequest) GetGraduationThreshold() float32`

GetGraduationThreshold returns the GraduationThreshold field if non-nil, zero value otherwise.

### GetGraduationThresholdOk

`func (o *CreateABTestRequest) GetGraduationThresholdOk() (*float32, bool)`

GetGraduationThresholdOk returns a tuple with the GraduationThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraduationThreshold

`func (o *CreateABTestRequest) SetGraduationThreshold(v float32)`

SetGraduationThreshold sets GraduationThreshold field to given value.

### HasGraduationThreshold

`func (o *CreateABTestRequest) HasGraduationThreshold() bool`

HasGraduationThreshold returns a boolean if a field has been set.

### GetStartDate

`func (o *CreateABTestRequest) GetStartDate() time.Time`

GetStartDate returns the StartDate field if non-nil, zero value otherwise.

### GetStartDateOk

`func (o *CreateABTestRequest) GetStartDateOk() (*time.Time, bool)`

GetStartDateOk returns a tuple with the StartDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartDate

`func (o *CreateABTestRequest) SetStartDate(v time.Time)`

SetStartDate sets StartDate field to given value.

### HasStartDate

`func (o *CreateABTestRequest) HasStartDate() bool`

HasStartDate returns a boolean if a field has been set.

### GetEndDate

`func (o *CreateABTestRequest) GetEndDate() time.Time`

GetEndDate returns the EndDate field if non-nil, zero value otherwise.

### GetEndDateOk

`func (o *CreateABTestRequest) GetEndDateOk() (*time.Time, bool)`

GetEndDateOk returns a tuple with the EndDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndDate

`func (o *CreateABTestRequest) SetEndDate(v time.Time)`

SetEndDate sets EndDate field to given value.

### HasEndDate

`func (o *CreateABTestRequest) HasEndDate() bool`

HasEndDate returns a boolean if a field has been set.

### GetDurationDays

`func (o *CreateABTestRequest) GetDurationDays() int32`

GetDurationDays returns the DurationDays field if non-nil, zero value otherwise.

### GetDurationDaysOk

`func (o *CreateABTestRequest) GetDurationDaysOk() (*int32, bool)`

GetDurationDaysOk returns a tuple with the DurationDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationDays

`func (o *CreateABTestRequest) SetDurationDays(v int32)`

SetDurationDays sets DurationDays field to given value.

### HasDurationDays

`func (o *CreateABTestRequest) HasDurationDays() bool`

HasDurationDays returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


