# ABTestStatisticsOverallSampleRatioMismatch

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Detected** | Pointer to **bool** | True when the split is off by more than chance explains (chi-square p &lt; 0.001). The result is then not trusted and the test is never graduated automatically. | [optional] 
**PValue** | Pointer to **float32** | Chi-square p-value of the split | [optional] 

## Methods

### NewABTestStatisticsOverallSampleRatioMismatch

`func NewABTestStatisticsOverallSampleRatioMismatch() *ABTestStatisticsOverallSampleRatioMismatch`

NewABTestStatisticsOverallSampleRatioMismatch instantiates a new ABTestStatisticsOverallSampleRatioMismatch object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestStatisticsOverallSampleRatioMismatchWithDefaults

`func NewABTestStatisticsOverallSampleRatioMismatchWithDefaults() *ABTestStatisticsOverallSampleRatioMismatch`

NewABTestStatisticsOverallSampleRatioMismatchWithDefaults instantiates a new ABTestStatisticsOverallSampleRatioMismatch object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDetected

`func (o *ABTestStatisticsOverallSampleRatioMismatch) GetDetected() bool`

GetDetected returns the Detected field if non-nil, zero value otherwise.

### GetDetectedOk

`func (o *ABTestStatisticsOverallSampleRatioMismatch) GetDetectedOk() (*bool, bool)`

GetDetectedOk returns a tuple with the Detected field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetected

`func (o *ABTestStatisticsOverallSampleRatioMismatch) SetDetected(v bool)`

SetDetected sets Detected field to given value.

### HasDetected

`func (o *ABTestStatisticsOverallSampleRatioMismatch) HasDetected() bool`

HasDetected returns a boolean if a field has been set.

### GetPValue

`func (o *ABTestStatisticsOverallSampleRatioMismatch) GetPValue() float32`

GetPValue returns the PValue field if non-nil, zero value otherwise.

### GetPValueOk

`func (o *ABTestStatisticsOverallSampleRatioMismatch) GetPValueOk() (*float32, bool)`

GetPValueOk returns a tuple with the PValue field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPValue

`func (o *ABTestStatisticsOverallSampleRatioMismatch) SetPValue(v float32)`

SetPValue sets PValue field to given value.

### HasPValue

`func (o *ABTestStatisticsOverallSampleRatioMismatch) HasPValue() bool`

HasPValue returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


