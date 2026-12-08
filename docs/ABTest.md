# ABTest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for the A/B test | [optional] 
**CreatorId** | Pointer to **string** | ID of the user who created this test | [optional] 
**OrganizationId** | Pointer to **NullableString** | ID of the workspace (organization) the test belongs to | [optional] 
**ProjectId** | Pointer to **string** | The project the test is filed in. Everyone who can open that project can open the test, and every version shows a composition of that project. It is set when the test is created and an edit never changes it; the test moves with its project when the project is moved to another workspace.  | [optional] 
**WorkspaceType** | Pointer to **string** | Workspace type, always organization (there is no personal workspace any more) | [optional] 
**ManagedUserId** | Pointer to **NullableString** | The customer of a partner (a managed user) this test was made for. It is set when the test is created with the partner&#39;s key and the customer&#39;s header (&#x60;X-Managed-User-Id&#x60; or &#x60;X-Managed-User-External-Id&#x60;), and never changes; null for a test made without one. In the list of a partner&#39;s own workspace, a test with no tag of its own shows the customer who made the composition of its first version, when there is one. It is not a field to send: the customer comes from the header.  | [optional] 
**ManagedUserExternalId** | Pointer to **NullableString** | Your own id for that customer (the &#x60;externalId&#x60; you registered it with). Only in the list of a partner&#39;s own workspace. | [optional] 
**Name** | Pointer to **string** | Display name for the A/B test | [optional] 
**Description** | Pointer to **string** | Optional description of what the test is measuring | [optional] 
**Status** | Pointer to **string** | Current status of the test | [optional] 
**Revision** | Pointer to **int32** | Optimistic concurrency revision; bumped on each person-driven change to the test. | [optional] [readonly] 
**SuccessMetrics** | Pointer to **[]string** | Array of success metrics being tracked | [optional] 
**PrimaryMetric** | Pointer to **string** | Primary metric used for statistical significance | [optional] 
**ConfidenceLevel** | Pointer to **float32** | Required confidence level (e.g., 0.95 for 95%) | [optional] 
**MinSampleSize** | Pointer to **int32** | Minimum sample size required before results are considered valid | [optional] 
**AutoGraduate** | Pointer to **bool** | Whether the test should automatically graduate when significance is reached | [optional] 
**GraduationThreshold** | Pointer to **float32** | Threshold for automatic graduation | [optional] 
**StartDate** | Pointer to **time.Time** | When the test started or will start | [optional] 
**EndDate** | Pointer to **time.Time** | When the test ended or will end | [optional] 
**DurationDays** | Pointer to **int32** | Duration of the test in days | [optional] 
**WinningVariantId** | Pointer to **string** | ID of the winning variant (if test has concluded) | [optional] 
**GraduatedAt** | Pointer to **time.Time** | When the test was graduated | [optional] 
**StatisticalSignificance** | Pointer to **float32** | Statistical significance level achieved | [optional] 
**CreatedAt** | Pointer to **time.Time** | When the test was created | [optional] 
**UpdatedAt** | Pointer to **time.Time** | When the test was last updated | [optional] 
**Variants** | Pointer to [**[]ABTestVariant**](ABTestVariant.md) | Associated test variants | [optional] 

## Methods

### NewABTest

`func NewABTest() *ABTest`

NewABTest instantiates a new ABTest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestWithDefaults

`func NewABTestWithDefaults() *ABTest`

NewABTestWithDefaults instantiates a new ABTest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ABTest) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ABTest) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ABTest) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ABTest) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCreatorId

`func (o *ABTest) GetCreatorId() string`

GetCreatorId returns the CreatorId field if non-nil, zero value otherwise.

### GetCreatorIdOk

`func (o *ABTest) GetCreatorIdOk() (*string, bool)`

GetCreatorIdOk returns a tuple with the CreatorId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatorId

`func (o *ABTest) SetCreatorId(v string)`

SetCreatorId sets CreatorId field to given value.

### HasCreatorId

`func (o *ABTest) HasCreatorId() bool`

HasCreatorId returns a boolean if a field has been set.

### GetOrganizationId

`func (o *ABTest) GetOrganizationId() string`

GetOrganizationId returns the OrganizationId field if non-nil, zero value otherwise.

### GetOrganizationIdOk

`func (o *ABTest) GetOrganizationIdOk() (*string, bool)`

GetOrganizationIdOk returns a tuple with the OrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganizationId

`func (o *ABTest) SetOrganizationId(v string)`

SetOrganizationId sets OrganizationId field to given value.

### HasOrganizationId

`func (o *ABTest) HasOrganizationId() bool`

HasOrganizationId returns a boolean if a field has been set.

### SetOrganizationIdNil

`func (o *ABTest) SetOrganizationIdNil(b bool)`

 SetOrganizationIdNil sets the value for OrganizationId to be an explicit nil

### UnsetOrganizationId
`func (o *ABTest) UnsetOrganizationId()`

UnsetOrganizationId ensures that no value is present for OrganizationId, not even an explicit nil
### GetProjectId

`func (o *ABTest) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *ABTest) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *ABTest) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *ABTest) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetWorkspaceType

`func (o *ABTest) GetWorkspaceType() string`

GetWorkspaceType returns the WorkspaceType field if non-nil, zero value otherwise.

### GetWorkspaceTypeOk

`func (o *ABTest) GetWorkspaceTypeOk() (*string, bool)`

GetWorkspaceTypeOk returns a tuple with the WorkspaceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWorkspaceType

`func (o *ABTest) SetWorkspaceType(v string)`

SetWorkspaceType sets WorkspaceType field to given value.

### HasWorkspaceType

`func (o *ABTest) HasWorkspaceType() bool`

HasWorkspaceType returns a boolean if a field has been set.

### GetManagedUserId

`func (o *ABTest) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *ABTest) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *ABTest) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.

### HasManagedUserId

`func (o *ABTest) HasManagedUserId() bool`

HasManagedUserId returns a boolean if a field has been set.

### SetManagedUserIdNil

`func (o *ABTest) SetManagedUserIdNil(b bool)`

 SetManagedUserIdNil sets the value for ManagedUserId to be an explicit nil

### UnsetManagedUserId
`func (o *ABTest) UnsetManagedUserId()`

UnsetManagedUserId ensures that no value is present for ManagedUserId, not even an explicit nil
### GetManagedUserExternalId

`func (o *ABTest) GetManagedUserExternalId() string`

GetManagedUserExternalId returns the ManagedUserExternalId field if non-nil, zero value otherwise.

### GetManagedUserExternalIdOk

`func (o *ABTest) GetManagedUserExternalIdOk() (*string, bool)`

GetManagedUserExternalIdOk returns a tuple with the ManagedUserExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserExternalId

`func (o *ABTest) SetManagedUserExternalId(v string)`

SetManagedUserExternalId sets ManagedUserExternalId field to given value.

### HasManagedUserExternalId

`func (o *ABTest) HasManagedUserExternalId() bool`

HasManagedUserExternalId returns a boolean if a field has been set.

### SetManagedUserExternalIdNil

`func (o *ABTest) SetManagedUserExternalIdNil(b bool)`

 SetManagedUserExternalIdNil sets the value for ManagedUserExternalId to be an explicit nil

### UnsetManagedUserExternalId
`func (o *ABTest) UnsetManagedUserExternalId()`

UnsetManagedUserExternalId ensures that no value is present for ManagedUserExternalId, not even an explicit nil
### GetName

`func (o *ABTest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ABTest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ABTest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ABTest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *ABTest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ABTest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ABTest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ABTest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetStatus

`func (o *ABTest) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ABTest) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ABTest) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ABTest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetRevision

`func (o *ABTest) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *ABTest) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *ABTest) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *ABTest) HasRevision() bool`

HasRevision returns a boolean if a field has been set.

### GetSuccessMetrics

`func (o *ABTest) GetSuccessMetrics() []string`

GetSuccessMetrics returns the SuccessMetrics field if non-nil, zero value otherwise.

### GetSuccessMetricsOk

`func (o *ABTest) GetSuccessMetricsOk() (*[]string, bool)`

GetSuccessMetricsOk returns a tuple with the SuccessMetrics field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccessMetrics

`func (o *ABTest) SetSuccessMetrics(v []string)`

SetSuccessMetrics sets SuccessMetrics field to given value.

### HasSuccessMetrics

`func (o *ABTest) HasSuccessMetrics() bool`

HasSuccessMetrics returns a boolean if a field has been set.

### GetPrimaryMetric

`func (o *ABTest) GetPrimaryMetric() string`

GetPrimaryMetric returns the PrimaryMetric field if non-nil, zero value otherwise.

### GetPrimaryMetricOk

`func (o *ABTest) GetPrimaryMetricOk() (*string, bool)`

GetPrimaryMetricOk returns a tuple with the PrimaryMetric field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryMetric

`func (o *ABTest) SetPrimaryMetric(v string)`

SetPrimaryMetric sets PrimaryMetric field to given value.

### HasPrimaryMetric

`func (o *ABTest) HasPrimaryMetric() bool`

HasPrimaryMetric returns a boolean if a field has been set.

### GetConfidenceLevel

`func (o *ABTest) GetConfidenceLevel() float32`

GetConfidenceLevel returns the ConfidenceLevel field if non-nil, zero value otherwise.

### GetConfidenceLevelOk

`func (o *ABTest) GetConfidenceLevelOk() (*float32, bool)`

GetConfidenceLevelOk returns a tuple with the ConfidenceLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidenceLevel

`func (o *ABTest) SetConfidenceLevel(v float32)`

SetConfidenceLevel sets ConfidenceLevel field to given value.

### HasConfidenceLevel

`func (o *ABTest) HasConfidenceLevel() bool`

HasConfidenceLevel returns a boolean if a field has been set.

### GetMinSampleSize

`func (o *ABTest) GetMinSampleSize() int32`

GetMinSampleSize returns the MinSampleSize field if non-nil, zero value otherwise.

### GetMinSampleSizeOk

`func (o *ABTest) GetMinSampleSizeOk() (*int32, bool)`

GetMinSampleSizeOk returns a tuple with the MinSampleSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinSampleSize

`func (o *ABTest) SetMinSampleSize(v int32)`

SetMinSampleSize sets MinSampleSize field to given value.

### HasMinSampleSize

`func (o *ABTest) HasMinSampleSize() bool`

HasMinSampleSize returns a boolean if a field has been set.

### GetAutoGraduate

`func (o *ABTest) GetAutoGraduate() bool`

GetAutoGraduate returns the AutoGraduate field if non-nil, zero value otherwise.

### GetAutoGraduateOk

`func (o *ABTest) GetAutoGraduateOk() (*bool, bool)`

GetAutoGraduateOk returns a tuple with the AutoGraduate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAutoGraduate

`func (o *ABTest) SetAutoGraduate(v bool)`

SetAutoGraduate sets AutoGraduate field to given value.

### HasAutoGraduate

`func (o *ABTest) HasAutoGraduate() bool`

HasAutoGraduate returns a boolean if a field has been set.

### GetGraduationThreshold

`func (o *ABTest) GetGraduationThreshold() float32`

GetGraduationThreshold returns the GraduationThreshold field if non-nil, zero value otherwise.

### GetGraduationThresholdOk

`func (o *ABTest) GetGraduationThresholdOk() (*float32, bool)`

GetGraduationThresholdOk returns a tuple with the GraduationThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraduationThreshold

`func (o *ABTest) SetGraduationThreshold(v float32)`

SetGraduationThreshold sets GraduationThreshold field to given value.

### HasGraduationThreshold

`func (o *ABTest) HasGraduationThreshold() bool`

HasGraduationThreshold returns a boolean if a field has been set.

### GetStartDate

`func (o *ABTest) GetStartDate() time.Time`

GetStartDate returns the StartDate field if non-nil, zero value otherwise.

### GetStartDateOk

`func (o *ABTest) GetStartDateOk() (*time.Time, bool)`

GetStartDateOk returns a tuple with the StartDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartDate

`func (o *ABTest) SetStartDate(v time.Time)`

SetStartDate sets StartDate field to given value.

### HasStartDate

`func (o *ABTest) HasStartDate() bool`

HasStartDate returns a boolean if a field has been set.

### GetEndDate

`func (o *ABTest) GetEndDate() time.Time`

GetEndDate returns the EndDate field if non-nil, zero value otherwise.

### GetEndDateOk

`func (o *ABTest) GetEndDateOk() (*time.Time, bool)`

GetEndDateOk returns a tuple with the EndDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndDate

`func (o *ABTest) SetEndDate(v time.Time)`

SetEndDate sets EndDate field to given value.

### HasEndDate

`func (o *ABTest) HasEndDate() bool`

HasEndDate returns a boolean if a field has been set.

### GetDurationDays

`func (o *ABTest) GetDurationDays() int32`

GetDurationDays returns the DurationDays field if non-nil, zero value otherwise.

### GetDurationDaysOk

`func (o *ABTest) GetDurationDaysOk() (*int32, bool)`

GetDurationDaysOk returns a tuple with the DurationDays field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationDays

`func (o *ABTest) SetDurationDays(v int32)`

SetDurationDays sets DurationDays field to given value.

### HasDurationDays

`func (o *ABTest) HasDurationDays() bool`

HasDurationDays returns a boolean if a field has been set.

### GetWinningVariantId

`func (o *ABTest) GetWinningVariantId() string`

GetWinningVariantId returns the WinningVariantId field if non-nil, zero value otherwise.

### GetWinningVariantIdOk

`func (o *ABTest) GetWinningVariantIdOk() (*string, bool)`

GetWinningVariantIdOk returns a tuple with the WinningVariantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWinningVariantId

`func (o *ABTest) SetWinningVariantId(v string)`

SetWinningVariantId sets WinningVariantId field to given value.

### HasWinningVariantId

`func (o *ABTest) HasWinningVariantId() bool`

HasWinningVariantId returns a boolean if a field has been set.

### GetGraduatedAt

`func (o *ABTest) GetGraduatedAt() time.Time`

GetGraduatedAt returns the GraduatedAt field if non-nil, zero value otherwise.

### GetGraduatedAtOk

`func (o *ABTest) GetGraduatedAtOk() (*time.Time, bool)`

GetGraduatedAtOk returns a tuple with the GraduatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGraduatedAt

`func (o *ABTest) SetGraduatedAt(v time.Time)`

SetGraduatedAt sets GraduatedAt field to given value.

### HasGraduatedAt

`func (o *ABTest) HasGraduatedAt() bool`

HasGraduatedAt returns a boolean if a field has been set.

### GetStatisticalSignificance

`func (o *ABTest) GetStatisticalSignificance() float32`

GetStatisticalSignificance returns the StatisticalSignificance field if non-nil, zero value otherwise.

### GetStatisticalSignificanceOk

`func (o *ABTest) GetStatisticalSignificanceOk() (*float32, bool)`

GetStatisticalSignificanceOk returns a tuple with the StatisticalSignificance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatisticalSignificance

`func (o *ABTest) SetStatisticalSignificance(v float32)`

SetStatisticalSignificance sets StatisticalSignificance field to given value.

### HasStatisticalSignificance

`func (o *ABTest) HasStatisticalSignificance() bool`

HasStatisticalSignificance returns a boolean if a field has been set.

### GetCreatedAt

`func (o *ABTest) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ABTest) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ABTest) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ABTest) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *ABTest) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *ABTest) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *ABTest) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *ABTest) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetVariants

`func (o *ABTest) GetVariants() []ABTestVariant`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *ABTest) GetVariantsOk() (*[]ABTestVariant, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *ABTest) SetVariants(v []ABTestVariant)`

SetVariants sets Variants field to given value.

### HasVariants

`func (o *ABTest) HasVariants() bool`

HasVariants returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


