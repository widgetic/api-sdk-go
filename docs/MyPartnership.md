# MyPartnership

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Phase** | **string** | &#x60;in_force&#x60; while no end date is set. &#x60;ending&#x60; from the day an end date is set until it has passed. &#x60;winding_down&#x60; for 60 days after it. &#x60;closed&#x60; after that. &#x60;erased&#x60; once Widgetic has erased what it held for the partner.  | 
**EndsOn** | **NullableString** | The last day the partnership is in force; null while no end date is set | 
**WindDownEndsOn** | **NullableString** | The last day of the wind-down; the day after it the partnership is closed. Null while no end date is set | 
**DaysLeft** | **NullableInt32** | The whole days left in the current phase: to the end date while &#x60;ending&#x60;, to the end of the wind-down while &#x60;winding_down&#x60; (0 on the last day of each). Null in every other phase.  | 

## Methods

### NewMyPartnership

`func NewMyPartnership(phase string, endsOn NullableString, windDownEndsOn NullableString, daysLeft NullableInt32, ) *MyPartnership`

NewMyPartnership instantiates a new MyPartnership object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMyPartnershipWithDefaults

`func NewMyPartnershipWithDefaults() *MyPartnership`

NewMyPartnershipWithDefaults instantiates a new MyPartnership object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPhase

`func (o *MyPartnership) GetPhase() string`

GetPhase returns the Phase field if non-nil, zero value otherwise.

### GetPhaseOk

`func (o *MyPartnership) GetPhaseOk() (*string, bool)`

GetPhaseOk returns a tuple with the Phase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhase

`func (o *MyPartnership) SetPhase(v string)`

SetPhase sets Phase field to given value.


### GetEndsOn

`func (o *MyPartnership) GetEndsOn() string`

GetEndsOn returns the EndsOn field if non-nil, zero value otherwise.

### GetEndsOnOk

`func (o *MyPartnership) GetEndsOnOk() (*string, bool)`

GetEndsOnOk returns a tuple with the EndsOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndsOn

`func (o *MyPartnership) SetEndsOn(v string)`

SetEndsOn sets EndsOn field to given value.


### SetEndsOnNil

`func (o *MyPartnership) SetEndsOnNil(b bool)`

 SetEndsOnNil sets the value for EndsOn to be an explicit nil

### UnsetEndsOn
`func (o *MyPartnership) UnsetEndsOn()`

UnsetEndsOn ensures that no value is present for EndsOn, not even an explicit nil
### GetWindDownEndsOn

`func (o *MyPartnership) GetWindDownEndsOn() string`

GetWindDownEndsOn returns the WindDownEndsOn field if non-nil, zero value otherwise.

### GetWindDownEndsOnOk

`func (o *MyPartnership) GetWindDownEndsOnOk() (*string, bool)`

GetWindDownEndsOnOk returns a tuple with the WindDownEndsOn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWindDownEndsOn

`func (o *MyPartnership) SetWindDownEndsOn(v string)`

SetWindDownEndsOn sets WindDownEndsOn field to given value.


### SetWindDownEndsOnNil

`func (o *MyPartnership) SetWindDownEndsOnNil(b bool)`

 SetWindDownEndsOnNil sets the value for WindDownEndsOn to be an explicit nil

### UnsetWindDownEndsOn
`func (o *MyPartnership) UnsetWindDownEndsOn()`

UnsetWindDownEndsOn ensures that no value is present for WindDownEndsOn, not even an explicit nil
### GetDaysLeft

`func (o *MyPartnership) GetDaysLeft() int32`

GetDaysLeft returns the DaysLeft field if non-nil, zero value otherwise.

### GetDaysLeftOk

`func (o *MyPartnership) GetDaysLeftOk() (*int32, bool)`

GetDaysLeftOk returns a tuple with the DaysLeft field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDaysLeft

`func (o *MyPartnership) SetDaysLeft(v int32)`

SetDaysLeft sets DaysLeft field to given value.


### SetDaysLeftNil

`func (o *MyPartnership) SetDaysLeftNil(b bool)`

 SetDaysLeftNil sets the value for DaysLeft to be an explicit nil

### UnsetDaysLeft
`func (o *MyPartnership) UnsetDaysLeft()`

UnsetDaysLeft ensures that no value is present for DaysLeft, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


