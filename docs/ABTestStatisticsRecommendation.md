# ABTestStatisticsRecommendation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Action** | Pointer to **string** | What the API advises doing with the test | [optional] 
**Reason** | Pointer to **string** |  | [optional] 
**MinAdditionalSamples** | Pointer to **int32** | How many more impressions the test needs before it can be judged (only when it needs more) | [optional] 

## Methods

### NewABTestStatisticsRecommendation

`func NewABTestStatisticsRecommendation() *ABTestStatisticsRecommendation`

NewABTestStatisticsRecommendation instantiates a new ABTestStatisticsRecommendation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestStatisticsRecommendationWithDefaults

`func NewABTestStatisticsRecommendationWithDefaults() *ABTestStatisticsRecommendation`

NewABTestStatisticsRecommendationWithDefaults instantiates a new ABTestStatisticsRecommendation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAction

`func (o *ABTestStatisticsRecommendation) GetAction() string`

GetAction returns the Action field if non-nil, zero value otherwise.

### GetActionOk

`func (o *ABTestStatisticsRecommendation) GetActionOk() (*string, bool)`

GetActionOk returns a tuple with the Action field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAction

`func (o *ABTestStatisticsRecommendation) SetAction(v string)`

SetAction sets Action field to given value.

### HasAction

`func (o *ABTestStatisticsRecommendation) HasAction() bool`

HasAction returns a boolean if a field has been set.

### GetReason

`func (o *ABTestStatisticsRecommendation) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *ABTestStatisticsRecommendation) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *ABTestStatisticsRecommendation) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *ABTestStatisticsRecommendation) HasReason() bool`

HasReason returns a boolean if a field has been set.

### GetMinAdditionalSamples

`func (o *ABTestStatisticsRecommendation) GetMinAdditionalSamples() int32`

GetMinAdditionalSamples returns the MinAdditionalSamples field if non-nil, zero value otherwise.

### GetMinAdditionalSamplesOk

`func (o *ABTestStatisticsRecommendation) GetMinAdditionalSamplesOk() (*int32, bool)`

GetMinAdditionalSamplesOk returns a tuple with the MinAdditionalSamples field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMinAdditionalSamples

`func (o *ABTestStatisticsRecommendation) SetMinAdditionalSamples(v int32)`

SetMinAdditionalSamples sets MinAdditionalSamples field to given value.

### HasMinAdditionalSamples

`func (o *ABTestStatisticsRecommendation) HasMinAdditionalSamples() bool`

HasMinAdditionalSamples returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


