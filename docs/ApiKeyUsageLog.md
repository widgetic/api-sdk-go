# ApiKeyUsageLog

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**KeyId** | **string** | The key the call was made with | 
**Timestamp** | **time.Time** |  | 
**Path** | **string** |  | 
**Method** | **string** |  | 
**Status** | **int32** | The HTTP status the call ended with | 
**Kind** | Pointer to **NullableString** |  | [optional] 
**Details** | Pointer to **map[string]interface{}** | What was recorded about the call | [optional] 

## Methods

### NewApiKeyUsageLog

`func NewApiKeyUsageLog(id string, keyId string, timestamp time.Time, path string, method string, status int32, ) *ApiKeyUsageLog`

NewApiKeyUsageLog instantiates a new ApiKeyUsageLog object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApiKeyUsageLogWithDefaults

`func NewApiKeyUsageLogWithDefaults() *ApiKeyUsageLog`

NewApiKeyUsageLogWithDefaults instantiates a new ApiKeyUsageLog object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *ApiKeyUsageLog) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ApiKeyUsageLog) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ApiKeyUsageLog) SetId(v string)`

SetId sets Id field to given value.


### GetKeyId

`func (o *ApiKeyUsageLog) GetKeyId() string`

GetKeyId returns the KeyId field if non-nil, zero value otherwise.

### GetKeyIdOk

`func (o *ApiKeyUsageLog) GetKeyIdOk() (*string, bool)`

GetKeyIdOk returns a tuple with the KeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyId

`func (o *ApiKeyUsageLog) SetKeyId(v string)`

SetKeyId sets KeyId field to given value.


### GetTimestamp

`func (o *ApiKeyUsageLog) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *ApiKeyUsageLog) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *ApiKeyUsageLog) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.


### GetPath

`func (o *ApiKeyUsageLog) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *ApiKeyUsageLog) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *ApiKeyUsageLog) SetPath(v string)`

SetPath sets Path field to given value.


### GetMethod

`func (o *ApiKeyUsageLog) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *ApiKeyUsageLog) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *ApiKeyUsageLog) SetMethod(v string)`

SetMethod sets Method field to given value.


### GetStatus

`func (o *ApiKeyUsageLog) GetStatus() int32`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ApiKeyUsageLog) GetStatusOk() (*int32, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ApiKeyUsageLog) SetStatus(v int32)`

SetStatus sets Status field to given value.


### GetKind

`func (o *ApiKeyUsageLog) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *ApiKeyUsageLog) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *ApiKeyUsageLog) SetKind(v string)`

SetKind sets Kind field to given value.

### HasKind

`func (o *ApiKeyUsageLog) HasKind() bool`

HasKind returns a boolean if a field has been set.

### SetKindNil

`func (o *ApiKeyUsageLog) SetKindNil(b bool)`

 SetKindNil sets the value for Kind to be an explicit nil

### UnsetKind
`func (o *ApiKeyUsageLog) UnsetKind()`

UnsetKind ensures that no value is present for Kind, not even an explicit nil
### GetDetails

`func (o *ApiKeyUsageLog) GetDetails() map[string]interface{}`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *ApiKeyUsageLog) GetDetailsOk() (*map[string]interface{}, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *ApiKeyUsageLog) SetDetails(v map[string]interface{})`

SetDetails sets Details field to given value.

### HasDetails

`func (o *ApiKeyUsageLog) HasDetails() bool`

HasDetails returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


