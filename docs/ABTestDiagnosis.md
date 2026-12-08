# ABTestDiagnosis

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HasMeaningfulContrast** | Pointer to **bool** | Whether the versions differ in a way that can explain a difference in results | [optional] 
**PrimaryDriver** | Pointer to **string** | The main thing the challenger changes | [optional] 
**CognitiveClarityScore** | Pointer to **float32** | How clear the challenger&#39;s message is to a visitor | [optional] 
**SafeToGraduate** | Pointer to **bool** | Whether the challenger is safe to promote (brand safety) | [optional] 
**QualitativeReason** | Pointer to **string** | The review&#39;s explanation, in plain words | [optional] 

## Methods

### NewABTestDiagnosis

`func NewABTestDiagnosis() *ABTestDiagnosis`

NewABTestDiagnosis instantiates a new ABTestDiagnosis object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewABTestDiagnosisWithDefaults

`func NewABTestDiagnosisWithDefaults() *ABTestDiagnosis`

NewABTestDiagnosisWithDefaults instantiates a new ABTestDiagnosis object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHasMeaningfulContrast

`func (o *ABTestDiagnosis) GetHasMeaningfulContrast() bool`

GetHasMeaningfulContrast returns the HasMeaningfulContrast field if non-nil, zero value otherwise.

### GetHasMeaningfulContrastOk

`func (o *ABTestDiagnosis) GetHasMeaningfulContrastOk() (*bool, bool)`

GetHasMeaningfulContrastOk returns a tuple with the HasMeaningfulContrast field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasMeaningfulContrast

`func (o *ABTestDiagnosis) SetHasMeaningfulContrast(v bool)`

SetHasMeaningfulContrast sets HasMeaningfulContrast field to given value.

### HasHasMeaningfulContrast

`func (o *ABTestDiagnosis) HasHasMeaningfulContrast() bool`

HasHasMeaningfulContrast returns a boolean if a field has been set.

### GetPrimaryDriver

`func (o *ABTestDiagnosis) GetPrimaryDriver() string`

GetPrimaryDriver returns the PrimaryDriver field if non-nil, zero value otherwise.

### GetPrimaryDriverOk

`func (o *ABTestDiagnosis) GetPrimaryDriverOk() (*string, bool)`

GetPrimaryDriverOk returns a tuple with the PrimaryDriver field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryDriver

`func (o *ABTestDiagnosis) SetPrimaryDriver(v string)`

SetPrimaryDriver sets PrimaryDriver field to given value.

### HasPrimaryDriver

`func (o *ABTestDiagnosis) HasPrimaryDriver() bool`

HasPrimaryDriver returns a boolean if a field has been set.

### GetCognitiveClarityScore

`func (o *ABTestDiagnosis) GetCognitiveClarityScore() float32`

GetCognitiveClarityScore returns the CognitiveClarityScore field if non-nil, zero value otherwise.

### GetCognitiveClarityScoreOk

`func (o *ABTestDiagnosis) GetCognitiveClarityScoreOk() (*float32, bool)`

GetCognitiveClarityScoreOk returns a tuple with the CognitiveClarityScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCognitiveClarityScore

`func (o *ABTestDiagnosis) SetCognitiveClarityScore(v float32)`

SetCognitiveClarityScore sets CognitiveClarityScore field to given value.

### HasCognitiveClarityScore

`func (o *ABTestDiagnosis) HasCognitiveClarityScore() bool`

HasCognitiveClarityScore returns a boolean if a field has been set.

### GetSafeToGraduate

`func (o *ABTestDiagnosis) GetSafeToGraduate() bool`

GetSafeToGraduate returns the SafeToGraduate field if non-nil, zero value otherwise.

### GetSafeToGraduateOk

`func (o *ABTestDiagnosis) GetSafeToGraduateOk() (*bool, bool)`

GetSafeToGraduateOk returns a tuple with the SafeToGraduate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSafeToGraduate

`func (o *ABTestDiagnosis) SetSafeToGraduate(v bool)`

SetSafeToGraduate sets SafeToGraduate field to given value.

### HasSafeToGraduate

`func (o *ABTestDiagnosis) HasSafeToGraduate() bool`

HasSafeToGraduate returns a boolean if a field has been set.

### GetQualitativeReason

`func (o *ABTestDiagnosis) GetQualitativeReason() string`

GetQualitativeReason returns the QualitativeReason field if non-nil, zero value otherwise.

### GetQualitativeReasonOk

`func (o *ABTestDiagnosis) GetQualitativeReasonOk() (*string, bool)`

GetQualitativeReasonOk returns a tuple with the QualitativeReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQualitativeReason

`func (o *ABTestDiagnosis) SetQualitativeReason(v string)`

SetQualitativeReason sets QualitativeReason field to given value.

### HasQualitativeReason

`func (o *ABTestDiagnosis) HasQualitativeReason() bool`

HasQualitativeReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


