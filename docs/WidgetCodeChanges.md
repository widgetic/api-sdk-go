# WidgetCodeChanges

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Files** | [**[]WidgetCodeChange**](WidgetCodeChange.md) | The files that changed, the code first, then data files such as JSON, then anything else. | 
**OmittedFiles** | **int32** | How many more files changed than &#x60;files&#x60; lists. 0 when every changed file is listed. | 

## Methods

### NewWidgetCodeChanges

`func NewWidgetCodeChanges(files []WidgetCodeChange, omittedFiles int32, ) *WidgetCodeChanges`

NewWidgetCodeChanges instantiates a new WidgetCodeChanges object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewWidgetCodeChangesWithDefaults

`func NewWidgetCodeChangesWithDefaults() *WidgetCodeChanges`

NewWidgetCodeChangesWithDefaults instantiates a new WidgetCodeChanges object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFiles

`func (o *WidgetCodeChanges) GetFiles() []WidgetCodeChange`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *WidgetCodeChanges) GetFilesOk() (*[]WidgetCodeChange, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *WidgetCodeChanges) SetFiles(v []WidgetCodeChange)`

SetFiles sets Files field to given value.


### GetOmittedFiles

`func (o *WidgetCodeChanges) GetOmittedFiles() int32`

GetOmittedFiles returns the OmittedFiles field if non-nil, zero value otherwise.

### GetOmittedFilesOk

`func (o *WidgetCodeChanges) GetOmittedFilesOk() (*int32, bool)`

GetOmittedFilesOk returns a tuple with the OmittedFiles field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOmittedFiles

`func (o *WidgetCodeChanges) SetOmittedFiles(v int32)`

SetOmittedFiles sets OmittedFiles field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


