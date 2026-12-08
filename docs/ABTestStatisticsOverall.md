# ABTestStatisticsOverall

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**TotalImpressions** | Pointer to **int32** | Visitors who were shown a version (impression events for tests recorded before visitors were counted; see counting) | [optional] 
**TotalConversions** | Pointer to **int32** | Visitors who converted, across all versions | [optional] 
**TotalImpressionEvents** | Pointer to **int32** | Every impression event received, a returning visitor counted each time | [optional] 
**TotalConversionEvents** | Pointer to **int32** | Every conversion event received, a repeat click counted each time | [optional] 
**Counting** | Pointer to **string** | What the counts and every rate and p-value are made of. &#x60;visitors&#x60;: one count per visitor. &#x60;events&#x60;: a test recorded before visitors were counted, which only has event counts. | [optional] 
**OverallConversionRate** | Pointer to **float32** | Conversions divided by impressions, as a fraction between 0 and 1 | [optional] 
**StatisticalPower** | Pointer to **float32** | The power of the test to see a real 10% relative lift over the control&#39;s rate, with the visitors its smallest version has so far (between 0 and 1). 0 until the control has a conversion rate to plan from. | [optional] 
**SampleSizeNeededPerVariant** | Pointer to **NullableInt32** | Visitors each version needs for 80% power at that lift; null while it cannot be worked out | [optional] 
**SampleRatioMismatch** | Pointer to [**ABTestStatisticsOverallSampleRatioMismatch**](ABTestStatisticsOverallSampleRatioMismatch.md) |  | [optional] 
**ConfidenceLevel** | Pointer to **float32** | The confidence the test is judged at, as a fraction (0.95 for 95%) | [optional] 

## Methods

### NewABTestStatisticsOverall

`func NewABTestStatisticsOverall() *ABTestStatisticsOverall`

NewABTestStatisticsOverall instantiates a new ABTestStatisticsOverall object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestStatisticsOverallWithDefaults

`func NewABTestStatisticsOverallWithDefaults() *ABTestStatisticsOverall`

NewABTestStatisticsOverallWithDefaults instantiates a new ABTestStatisticsOverall object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTotalImpressions

`func (o *ABTestStatisticsOverall) GetTotalImpressions() int32`

GetTotalImpressions returns the TotalImpressions field if non-nil, zero value otherwise.

### GetTotalImpressionsOk

`func (o *ABTestStatisticsOverall) GetTotalImpressionsOk() (*int32, bool)`

GetTotalImpressionsOk returns a tuple with the TotalImpressions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalImpressions

`func (o *ABTestStatisticsOverall) SetTotalImpressions(v int32)`

SetTotalImpressions sets TotalImpressions field to given value.

### HasTotalImpressions

`func (o *ABTestStatisticsOverall) HasTotalImpressions() bool`

HasTotalImpressions returns a boolean if a field has been set.

### GetTotalConversions

`func (o *ABTestStatisticsOverall) GetTotalConversions() int32`

GetTotalConversions returns the TotalConversions field if non-nil, zero value otherwise.

### GetTotalConversionsOk

`func (o *ABTestStatisticsOverall) GetTotalConversionsOk() (*int32, bool)`

GetTotalConversionsOk returns a tuple with the TotalConversions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalConversions

`func (o *ABTestStatisticsOverall) SetTotalConversions(v int32)`

SetTotalConversions sets TotalConversions field to given value.

### HasTotalConversions

`func (o *ABTestStatisticsOverall) HasTotalConversions() bool`

HasTotalConversions returns a boolean if a field has been set.

### GetTotalImpressionEvents

`func (o *ABTestStatisticsOverall) GetTotalImpressionEvents() int32`

GetTotalImpressionEvents returns the TotalImpressionEvents field if non-nil, zero value otherwise.

### GetTotalImpressionEventsOk

`func (o *ABTestStatisticsOverall) GetTotalImpressionEventsOk() (*int32, bool)`

GetTotalImpressionEventsOk returns a tuple with the TotalImpressionEvents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalImpressionEvents

`func (o *ABTestStatisticsOverall) SetTotalImpressionEvents(v int32)`

SetTotalImpressionEvents sets TotalImpressionEvents field to given value.

### HasTotalImpressionEvents

`func (o *ABTestStatisticsOverall) HasTotalImpressionEvents() bool`

HasTotalImpressionEvents returns a boolean if a field has been set.

### GetTotalConversionEvents

`func (o *ABTestStatisticsOverall) GetTotalConversionEvents() int32`

GetTotalConversionEvents returns the TotalConversionEvents field if non-nil, zero value otherwise.

### GetTotalConversionEventsOk

`func (o *ABTestStatisticsOverall) GetTotalConversionEventsOk() (*int32, bool)`

GetTotalConversionEventsOk returns a tuple with the TotalConversionEvents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalConversionEvents

`func (o *ABTestStatisticsOverall) SetTotalConversionEvents(v int32)`

SetTotalConversionEvents sets TotalConversionEvents field to given value.

### HasTotalConversionEvents

`func (o *ABTestStatisticsOverall) HasTotalConversionEvents() bool`

HasTotalConversionEvents returns a boolean if a field has been set.

### GetCounting

`func (o *ABTestStatisticsOverall) GetCounting() string`

GetCounting returns the Counting field if non-nil, zero value otherwise.

### GetCountingOk

`func (o *ABTestStatisticsOverall) GetCountingOk() (*string, bool)`

GetCountingOk returns a tuple with the Counting field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCounting

`func (o *ABTestStatisticsOverall) SetCounting(v string)`

SetCounting sets Counting field to given value.

### HasCounting

`func (o *ABTestStatisticsOverall) HasCounting() bool`

HasCounting returns a boolean if a field has been set.

### GetOverallConversionRate

`func (o *ABTestStatisticsOverall) GetOverallConversionRate() float32`

GetOverallConversionRate returns the OverallConversionRate field if non-nil, zero value otherwise.

### GetOverallConversionRateOk

`func (o *ABTestStatisticsOverall) GetOverallConversionRateOk() (*float32, bool)`

GetOverallConversionRateOk returns a tuple with the OverallConversionRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverallConversionRate

`func (o *ABTestStatisticsOverall) SetOverallConversionRate(v float32)`

SetOverallConversionRate sets OverallConversionRate field to given value.

### HasOverallConversionRate

`func (o *ABTestStatisticsOverall) HasOverallConversionRate() bool`

HasOverallConversionRate returns a boolean if a field has been set.

### GetStatisticalPower

`func (o *ABTestStatisticsOverall) GetStatisticalPower() float32`

GetStatisticalPower returns the StatisticalPower field if non-nil, zero value otherwise.

### GetStatisticalPowerOk

`func (o *ABTestStatisticsOverall) GetStatisticalPowerOk() (*float32, bool)`

GetStatisticalPowerOk returns a tuple with the StatisticalPower field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatisticalPower

`func (o *ABTestStatisticsOverall) SetStatisticalPower(v float32)`

SetStatisticalPower sets StatisticalPower field to given value.

### HasStatisticalPower

`func (o *ABTestStatisticsOverall) HasStatisticalPower() bool`

HasStatisticalPower returns a boolean if a field has been set.

### GetSampleSizeNeededPerVariant

`func (o *ABTestStatisticsOverall) GetSampleSizeNeededPerVariant() int32`

GetSampleSizeNeededPerVariant returns the SampleSizeNeededPerVariant field if non-nil, zero value otherwise.

### GetSampleSizeNeededPerVariantOk

`func (o *ABTestStatisticsOverall) GetSampleSizeNeededPerVariantOk() (*int32, bool)`

GetSampleSizeNeededPerVariantOk returns a tuple with the SampleSizeNeededPerVariant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSampleSizeNeededPerVariant

`func (o *ABTestStatisticsOverall) SetSampleSizeNeededPerVariant(v int32)`

SetSampleSizeNeededPerVariant sets SampleSizeNeededPerVariant field to given value.

### HasSampleSizeNeededPerVariant

`func (o *ABTestStatisticsOverall) HasSampleSizeNeededPerVariant() bool`

HasSampleSizeNeededPerVariant returns a boolean if a field has been set.

### SetSampleSizeNeededPerVariantNil

`func (o *ABTestStatisticsOverall) SetSampleSizeNeededPerVariantNil(b bool)`

 SetSampleSizeNeededPerVariantNil sets the value for SampleSizeNeededPerVariant to be an explicit nil

### UnsetSampleSizeNeededPerVariant
`func (o *ABTestStatisticsOverall) UnsetSampleSizeNeededPerVariant()`

UnsetSampleSizeNeededPerVariant ensures that no value is present for SampleSizeNeededPerVariant, not even an explicit nil
### GetSampleRatioMismatch

`func (o *ABTestStatisticsOverall) GetSampleRatioMismatch() ABTestStatisticsOverallSampleRatioMismatch`

GetSampleRatioMismatch returns the SampleRatioMismatch field if non-nil, zero value otherwise.

### GetSampleRatioMismatchOk

`func (o *ABTestStatisticsOverall) GetSampleRatioMismatchOk() (*ABTestStatisticsOverallSampleRatioMismatch, bool)`

GetSampleRatioMismatchOk returns a tuple with the SampleRatioMismatch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSampleRatioMismatch

`func (o *ABTestStatisticsOverall) SetSampleRatioMismatch(v ABTestStatisticsOverallSampleRatioMismatch)`

SetSampleRatioMismatch sets SampleRatioMismatch field to given value.

### HasSampleRatioMismatch

`func (o *ABTestStatisticsOverall) HasSampleRatioMismatch() bool`

HasSampleRatioMismatch returns a boolean if a field has been set.

### GetConfidenceLevel

`func (o *ABTestStatisticsOverall) GetConfidenceLevel() float32`

GetConfidenceLevel returns the ConfidenceLevel field if non-nil, zero value otherwise.

### GetConfidenceLevelOk

`func (o *ABTestStatisticsOverall) GetConfidenceLevelOk() (*float32, bool)`

GetConfidenceLevelOk returns a tuple with the ConfidenceLevel field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidenceLevel

`func (o *ABTestStatisticsOverall) SetConfidenceLevel(v float32)`

SetConfidenceLevel sets ConfidenceLevel field to given value.

### HasConfidenceLevel

`func (o *ABTestStatisticsOverall) HasConfidenceLevel() bool`

HasConfidenceLevel returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


