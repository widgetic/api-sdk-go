# ABTestStatistics

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Overall** | Pointer to [**ABTestStatisticsOverall**](ABTestStatisticsOverall.md) |  | [optional] 
**Variants** | Pointer to [**[]ABTestStatisticsVariantsInner**](ABTestStatisticsVariantsInner.md) | One entry per version, in the test&#39;s order (the first one is the control) | [optional] 
**Recommendation** | Pointer to [**ABTestStatisticsRecommendation**](ABTestStatisticsRecommendation.md) |  | [optional] 

## Methods

### NewABTestStatistics

`func NewABTestStatistics() *ABTestStatistics`

NewABTestStatistics instantiates a new ABTestStatistics object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestStatisticsWithDefaults

`func NewABTestStatisticsWithDefaults() *ABTestStatistics`

NewABTestStatisticsWithDefaults instantiates a new ABTestStatistics object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetOverall

`func (o *ABTestStatistics) GetOverall() ABTestStatisticsOverall`

GetOverall returns the Overall field if non-nil, zero value otherwise.

### GetOverallOk

`func (o *ABTestStatistics) GetOverallOk() (*ABTestStatisticsOverall, bool)`

GetOverallOk returns a tuple with the Overall field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverall

`func (o *ABTestStatistics) SetOverall(v ABTestStatisticsOverall)`

SetOverall sets Overall field to given value.

### HasOverall

`func (o *ABTestStatistics) HasOverall() bool`

HasOverall returns a boolean if a field has been set.

### GetVariants

`func (o *ABTestStatistics) GetVariants() []ABTestStatisticsVariantsInner`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *ABTestStatistics) GetVariantsOk() (*[]ABTestStatisticsVariantsInner, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *ABTestStatistics) SetVariants(v []ABTestStatisticsVariantsInner)`

SetVariants sets Variants field to given value.

### HasVariants

`func (o *ABTestStatistics) HasVariants() bool`

HasVariants returns a boolean if a field has been set.

### GetRecommendation

`func (o *ABTestStatistics) GetRecommendation() ABTestStatisticsRecommendation`

GetRecommendation returns the Recommendation field if non-nil, zero value otherwise.

### GetRecommendationOk

`func (o *ABTestStatistics) GetRecommendationOk() (*ABTestStatisticsRecommendation, bool)`

GetRecommendationOk returns a tuple with the Recommendation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecommendation

`func (o *ABTestStatistics) SetRecommendation(v ABTestStatisticsRecommendation)`

SetRecommendation sets Recommendation field to given value.

### HasRecommendation

`func (o *ABTestStatistics) HasRecommendation() bool`

HasRecommendation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


