# ABTestStatisticsVariantsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VariantId** | Pointer to **string** |  | [optional] 
**VariantName** | Pointer to **string** |  | [optional] 
**Impressions** | Pointer to **int32** | Visitors who saw this version | [optional] 
**Conversions** | Pointer to **int32** | Visitors who converted in this version | [optional] 
**RawImpressions** | Pointer to **int32** | Every impression event of this version, a returning visitor counted each time | [optional] 
**RawConversions** | Pointer to **int32** | Every conversion event of this version, a repeat click counted each time | [optional] 
**ConversionRate** | Pointer to **float32** | Conversions divided by impressions, as a fraction between 0 and 1 | [optional] 
**ConfidenceIntervalLower** | Pointer to **float32** | Lower bound of the conversion rate&#39;s confidence interval (Wilson score) | [optional] 
**ConfidenceIntervalUpper** | Pointer to **float32** | Upper bound of the conversion rate&#39;s confidence interval (Wilson score) | [optional] 
**ZScore** | Pointer to **float32** | Z-score of the version&#39;s rate against the control&#39;s | [optional] 
**PValue** | Pointer to **float32** | P-value of the version&#39;s rate against the control&#39;s | [optional] 
**IsWinner** | Pointer to **bool** | Whether the test ended with this version as the winner | [optional] 
**LiftPercentage** | Pointer to **float32** | How much better the version converts than the control, in percent | [optional] 
**StatisticalSignificance** | Pointer to **float32** | The test&#39;s confidence level when this version is significantly BETTER than the control, and 0 otherwise | [optional] 
**SignificantlyWorse** | Pointer to **bool** | True when this version is significantly WORSE than the control at the test&#39;s confidence level | [optional] 
**BayesianProbabilityToBeatControl** | Pointer to **NullableFloat32** | Probability, between 0 and 1, that the version beats the control | [optional] 

## Methods

### NewABTestStatisticsVariantsInner

`func NewABTestStatisticsVariantsInner() *ABTestStatisticsVariantsInner`

NewABTestStatisticsVariantsInner instantiates a new ABTestStatisticsVariantsInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestStatisticsVariantsInnerWithDefaults

`func NewABTestStatisticsVariantsInnerWithDefaults() *ABTestStatisticsVariantsInner`

NewABTestStatisticsVariantsInnerWithDefaults instantiates a new ABTestStatisticsVariantsInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVariantId

`func (o *ABTestStatisticsVariantsInner) GetVariantId() string`

GetVariantId returns the VariantId field if non-nil, zero value otherwise.

### GetVariantIdOk

`func (o *ABTestStatisticsVariantsInner) GetVariantIdOk() (*string, bool)`

GetVariantIdOk returns a tuple with the VariantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariantId

`func (o *ABTestStatisticsVariantsInner) SetVariantId(v string)`

SetVariantId sets VariantId field to given value.

### HasVariantId

`func (o *ABTestStatisticsVariantsInner) HasVariantId() bool`

HasVariantId returns a boolean if a field has been set.

### GetVariantName

`func (o *ABTestStatisticsVariantsInner) GetVariantName() string`

GetVariantName returns the VariantName field if non-nil, zero value otherwise.

### GetVariantNameOk

`func (o *ABTestStatisticsVariantsInner) GetVariantNameOk() (*string, bool)`

GetVariantNameOk returns a tuple with the VariantName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariantName

`func (o *ABTestStatisticsVariantsInner) SetVariantName(v string)`

SetVariantName sets VariantName field to given value.

### HasVariantName

`func (o *ABTestStatisticsVariantsInner) HasVariantName() bool`

HasVariantName returns a boolean if a field has been set.

### GetImpressions

`func (o *ABTestStatisticsVariantsInner) GetImpressions() int32`

GetImpressions returns the Impressions field if non-nil, zero value otherwise.

### GetImpressionsOk

`func (o *ABTestStatisticsVariantsInner) GetImpressionsOk() (*int32, bool)`

GetImpressionsOk returns a tuple with the Impressions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImpressions

`func (o *ABTestStatisticsVariantsInner) SetImpressions(v int32)`

SetImpressions sets Impressions field to given value.

### HasImpressions

`func (o *ABTestStatisticsVariantsInner) HasImpressions() bool`

HasImpressions returns a boolean if a field has been set.

### GetConversions

`func (o *ABTestStatisticsVariantsInner) GetConversions() int32`

GetConversions returns the Conversions field if non-nil, zero value otherwise.

### GetConversionsOk

`func (o *ABTestStatisticsVariantsInner) GetConversionsOk() (*int32, bool)`

GetConversionsOk returns a tuple with the Conversions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversions

`func (o *ABTestStatisticsVariantsInner) SetConversions(v int32)`

SetConversions sets Conversions field to given value.

### HasConversions

`func (o *ABTestStatisticsVariantsInner) HasConversions() bool`

HasConversions returns a boolean if a field has been set.

### GetRawImpressions

`func (o *ABTestStatisticsVariantsInner) GetRawImpressions() int32`

GetRawImpressions returns the RawImpressions field if non-nil, zero value otherwise.

### GetRawImpressionsOk

`func (o *ABTestStatisticsVariantsInner) GetRawImpressionsOk() (*int32, bool)`

GetRawImpressionsOk returns a tuple with the RawImpressions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRawImpressions

`func (o *ABTestStatisticsVariantsInner) SetRawImpressions(v int32)`

SetRawImpressions sets RawImpressions field to given value.

### HasRawImpressions

`func (o *ABTestStatisticsVariantsInner) HasRawImpressions() bool`

HasRawImpressions returns a boolean if a field has been set.

### GetRawConversions

`func (o *ABTestStatisticsVariantsInner) GetRawConversions() int32`

GetRawConversions returns the RawConversions field if non-nil, zero value otherwise.

### GetRawConversionsOk

`func (o *ABTestStatisticsVariantsInner) GetRawConversionsOk() (*int32, bool)`

GetRawConversionsOk returns a tuple with the RawConversions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRawConversions

`func (o *ABTestStatisticsVariantsInner) SetRawConversions(v int32)`

SetRawConversions sets RawConversions field to given value.

### HasRawConversions

`func (o *ABTestStatisticsVariantsInner) HasRawConversions() bool`

HasRawConversions returns a boolean if a field has been set.

### GetConversionRate

`func (o *ABTestStatisticsVariantsInner) GetConversionRate() float32`

GetConversionRate returns the ConversionRate field if non-nil, zero value otherwise.

### GetConversionRateOk

`func (o *ABTestStatisticsVariantsInner) GetConversionRateOk() (*float32, bool)`

GetConversionRateOk returns a tuple with the ConversionRate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConversionRate

`func (o *ABTestStatisticsVariantsInner) SetConversionRate(v float32)`

SetConversionRate sets ConversionRate field to given value.

### HasConversionRate

`func (o *ABTestStatisticsVariantsInner) HasConversionRate() bool`

HasConversionRate returns a boolean if a field has been set.

### GetConfidenceIntervalLower

`func (o *ABTestStatisticsVariantsInner) GetConfidenceIntervalLower() float32`

GetConfidenceIntervalLower returns the ConfidenceIntervalLower field if non-nil, zero value otherwise.

### GetConfidenceIntervalLowerOk

`func (o *ABTestStatisticsVariantsInner) GetConfidenceIntervalLowerOk() (*float32, bool)`

GetConfidenceIntervalLowerOk returns a tuple with the ConfidenceIntervalLower field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidenceIntervalLower

`func (o *ABTestStatisticsVariantsInner) SetConfidenceIntervalLower(v float32)`

SetConfidenceIntervalLower sets ConfidenceIntervalLower field to given value.

### HasConfidenceIntervalLower

`func (o *ABTestStatisticsVariantsInner) HasConfidenceIntervalLower() bool`

HasConfidenceIntervalLower returns a boolean if a field has been set.

### GetConfidenceIntervalUpper

`func (o *ABTestStatisticsVariantsInner) GetConfidenceIntervalUpper() float32`

GetConfidenceIntervalUpper returns the ConfidenceIntervalUpper field if non-nil, zero value otherwise.

### GetConfidenceIntervalUpperOk

`func (o *ABTestStatisticsVariantsInner) GetConfidenceIntervalUpperOk() (*float32, bool)`

GetConfidenceIntervalUpperOk returns a tuple with the ConfidenceIntervalUpper field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfidenceIntervalUpper

`func (o *ABTestStatisticsVariantsInner) SetConfidenceIntervalUpper(v float32)`

SetConfidenceIntervalUpper sets ConfidenceIntervalUpper field to given value.

### HasConfidenceIntervalUpper

`func (o *ABTestStatisticsVariantsInner) HasConfidenceIntervalUpper() bool`

HasConfidenceIntervalUpper returns a boolean if a field has been set.

### GetZScore

`func (o *ABTestStatisticsVariantsInner) GetZScore() float32`

GetZScore returns the ZScore field if non-nil, zero value otherwise.

### GetZScoreOk

`func (o *ABTestStatisticsVariantsInner) GetZScoreOk() (*float32, bool)`

GetZScoreOk returns a tuple with the ZScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZScore

`func (o *ABTestStatisticsVariantsInner) SetZScore(v float32)`

SetZScore sets ZScore field to given value.

### HasZScore

`func (o *ABTestStatisticsVariantsInner) HasZScore() bool`

HasZScore returns a boolean if a field has been set.

### GetPValue

`func (o *ABTestStatisticsVariantsInner) GetPValue() float32`

GetPValue returns the PValue field if non-nil, zero value otherwise.

### GetPValueOk

`func (o *ABTestStatisticsVariantsInner) GetPValueOk() (*float32, bool)`

GetPValueOk returns a tuple with the PValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPValue

`func (o *ABTestStatisticsVariantsInner) SetPValue(v float32)`

SetPValue sets PValue field to given value.

### HasPValue

`func (o *ABTestStatisticsVariantsInner) HasPValue() bool`

HasPValue returns a boolean if a field has been set.

### GetIsWinner

`func (o *ABTestStatisticsVariantsInner) GetIsWinner() bool`

GetIsWinner returns the IsWinner field if non-nil, zero value otherwise.

### GetIsWinnerOk

`func (o *ABTestStatisticsVariantsInner) GetIsWinnerOk() (*bool, bool)`

GetIsWinnerOk returns a tuple with the IsWinner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsWinner

`func (o *ABTestStatisticsVariantsInner) SetIsWinner(v bool)`

SetIsWinner sets IsWinner field to given value.

### HasIsWinner

`func (o *ABTestStatisticsVariantsInner) HasIsWinner() bool`

HasIsWinner returns a boolean if a field has been set.

### GetLiftPercentage

`func (o *ABTestStatisticsVariantsInner) GetLiftPercentage() float32`

GetLiftPercentage returns the LiftPercentage field if non-nil, zero value otherwise.

### GetLiftPercentageOk

`func (o *ABTestStatisticsVariantsInner) GetLiftPercentageOk() (*float32, bool)`

GetLiftPercentageOk returns a tuple with the LiftPercentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLiftPercentage

`func (o *ABTestStatisticsVariantsInner) SetLiftPercentage(v float32)`

SetLiftPercentage sets LiftPercentage field to given value.

### HasLiftPercentage

`func (o *ABTestStatisticsVariantsInner) HasLiftPercentage() bool`

HasLiftPercentage returns a boolean if a field has been set.

### GetStatisticalSignificance

`func (o *ABTestStatisticsVariantsInner) GetStatisticalSignificance() float32`

GetStatisticalSignificance returns the StatisticalSignificance field if non-nil, zero value otherwise.

### GetStatisticalSignificanceOk

`func (o *ABTestStatisticsVariantsInner) GetStatisticalSignificanceOk() (*float32, bool)`

GetStatisticalSignificanceOk returns a tuple with the StatisticalSignificance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatisticalSignificance

`func (o *ABTestStatisticsVariantsInner) SetStatisticalSignificance(v float32)`

SetStatisticalSignificance sets StatisticalSignificance field to given value.

### HasStatisticalSignificance

`func (o *ABTestStatisticsVariantsInner) HasStatisticalSignificance() bool`

HasStatisticalSignificance returns a boolean if a field has been set.

### GetSignificantlyWorse

`func (o *ABTestStatisticsVariantsInner) GetSignificantlyWorse() bool`

GetSignificantlyWorse returns the SignificantlyWorse field if non-nil, zero value otherwise.

### GetSignificantlyWorseOk

`func (o *ABTestStatisticsVariantsInner) GetSignificantlyWorseOk() (*bool, bool)`

GetSignificantlyWorseOk returns a tuple with the SignificantlyWorse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignificantlyWorse

`func (o *ABTestStatisticsVariantsInner) SetSignificantlyWorse(v bool)`

SetSignificantlyWorse sets SignificantlyWorse field to given value.

### HasSignificantlyWorse

`func (o *ABTestStatisticsVariantsInner) HasSignificantlyWorse() bool`

HasSignificantlyWorse returns a boolean if a field has been set.

### GetBayesianProbabilityToBeatControl

`func (o *ABTestStatisticsVariantsInner) GetBayesianProbabilityToBeatControl() float32`

GetBayesianProbabilityToBeatControl returns the BayesianProbabilityToBeatControl field if non-nil, zero value otherwise.

### GetBayesianProbabilityToBeatControlOk

`func (o *ABTestStatisticsVariantsInner) GetBayesianProbabilityToBeatControlOk() (*float32, bool)`

GetBayesianProbabilityToBeatControlOk returns a tuple with the BayesianProbabilityToBeatControl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBayesianProbabilityToBeatControl

`func (o *ABTestStatisticsVariantsInner) SetBayesianProbabilityToBeatControl(v float32)`

SetBayesianProbabilityToBeatControl sets BayesianProbabilityToBeatControl field to given value.

### HasBayesianProbabilityToBeatControl

`func (o *ABTestStatisticsVariantsInner) HasBayesianProbabilityToBeatControl() bool`

HasBayesianProbabilityToBeatControl returns a boolean if a field has been set.

### SetBayesianProbabilityToBeatControlNil

`func (o *ABTestStatisticsVariantsInner) SetBayesianProbabilityToBeatControlNil(b bool)`

 SetBayesianProbabilityToBeatControlNil sets the value for BayesianProbabilityToBeatControl to be an explicit nil

### UnsetBayesianProbabilityToBeatControl
`func (o *ABTestStatisticsVariantsInner) UnsetBayesianProbabilityToBeatControl()`

UnsetBayesianProbabilityToBeatControl ensures that no value is present for BayesianProbabilityToBeatControl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


