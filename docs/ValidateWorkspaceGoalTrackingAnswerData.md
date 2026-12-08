# ValidateWorkspaceGoalTrackingAnswerData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsValid** | Pointer to **bool** | Whether all compositions support the selected metrics | [optional] 
**Issues** | Pointer to [**[]ValidateWorkspaceGoalTrackingAnswerDataIssuesInner**](ValidateWorkspaceGoalTrackingAnswerDataIssuesInner.md) | Tracking issues found | [optional] 
**Recommendations** | Pointer to **[]string** | Recommendations for fixing issues | [optional] 

## Methods

### NewValidateWorkspaceGoalTrackingAnswerData

`func NewValidateWorkspaceGoalTrackingAnswerData() *ValidateWorkspaceGoalTrackingAnswerData`

NewValidateWorkspaceGoalTrackingAnswerData instantiates a new ValidateWorkspaceGoalTrackingAnswerData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewValidateWorkspaceGoalTrackingAnswerDataWithDefaults

`func NewValidateWorkspaceGoalTrackingAnswerDataWithDefaults() *ValidateWorkspaceGoalTrackingAnswerData`

NewValidateWorkspaceGoalTrackingAnswerDataWithDefaults instantiates a new ValidateWorkspaceGoalTrackingAnswerData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsValid

`func (o *ValidateWorkspaceGoalTrackingAnswerData) GetIsValid() bool`

GetIsValid returns the IsValid field if non-nil, zero value otherwise.

### GetIsValidOk

`func (o *ValidateWorkspaceGoalTrackingAnswerData) GetIsValidOk() (*bool, bool)`

GetIsValidOk returns a tuple with the IsValid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsValid

`func (o *ValidateWorkspaceGoalTrackingAnswerData) SetIsValid(v bool)`

SetIsValid sets IsValid field to given value.

### HasIsValid

`func (o *ValidateWorkspaceGoalTrackingAnswerData) HasIsValid() bool`

HasIsValid returns a boolean if a field has been set.

### GetIssues

`func (o *ValidateWorkspaceGoalTrackingAnswerData) GetIssues() []ValidateWorkspaceGoalTrackingAnswerDataIssuesInner`

GetIssues returns the Issues field if non-nil, zero value otherwise.

### GetIssuesOk

`func (o *ValidateWorkspaceGoalTrackingAnswerData) GetIssuesOk() (*[]ValidateWorkspaceGoalTrackingAnswerDataIssuesInner, bool)`

GetIssuesOk returns a tuple with the Issues field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssues

`func (o *ValidateWorkspaceGoalTrackingAnswerData) SetIssues(v []ValidateWorkspaceGoalTrackingAnswerDataIssuesInner)`

SetIssues sets Issues field to given value.

### HasIssues

`func (o *ValidateWorkspaceGoalTrackingAnswerData) HasIssues() bool`

HasIssues returns a boolean if a field has been set.

### GetRecommendations

`func (o *ValidateWorkspaceGoalTrackingAnswerData) GetRecommendations() []string`

GetRecommendations returns the Recommendations field if non-nil, zero value otherwise.

### GetRecommendationsOk

`func (o *ValidateWorkspaceGoalTrackingAnswerData) GetRecommendationsOk() (*[]string, bool)`

GetRecommendationsOk returns a tuple with the Recommendations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommendations

`func (o *ValidateWorkspaceGoalTrackingAnswerData) SetRecommendations(v []string)`

SetRecommendations sets Recommendations field to given value.

### HasRecommendations

`func (o *ValidateWorkspaceGoalTrackingAnswerData) HasRecommendations() bool`

HasRecommendations returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


