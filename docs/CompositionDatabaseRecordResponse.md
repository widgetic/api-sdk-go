# CompositionDatabaseRecordResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | **map[string]interface{}** | One row of one of the composition&#39;s tables. Its properties are the table&#39;s columns, named as the widget&#39;s &#x60;database.json&#x60; names them; the row&#39;s key is &#x60;id&#x60;. Read the table&#39;s columns with &#x60;getCompositionEntries&#x60; when you need the list.  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewCompositionDatabaseRecordResponse

`func NewCompositionDatabaseRecordResponse(success bool, data map[string]interface{}, ) *CompositionDatabaseRecordResponse`

NewCompositionDatabaseRecordResponse instantiates a new CompositionDatabaseRecordResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCompositionDatabaseRecordResponseWithDefaults

`func NewCompositionDatabaseRecordResponseWithDefaults() *CompositionDatabaseRecordResponse`

NewCompositionDatabaseRecordResponseWithDefaults instantiates a new CompositionDatabaseRecordResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *CompositionDatabaseRecordResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *CompositionDatabaseRecordResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *CompositionDatabaseRecordResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *CompositionDatabaseRecordResponse) GetData() map[string]interface{}`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *CompositionDatabaseRecordResponse) GetDataOk() (*map[string]interface{}, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *CompositionDatabaseRecordResponse) SetData(v map[string]interface{})`

SetData sets Data field to given value.


### GetMeta

`func (o *CompositionDatabaseRecordResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *CompositionDatabaseRecordResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *CompositionDatabaseRecordResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *CompositionDatabaseRecordResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


