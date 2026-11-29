# AiAnswersKnowledgeDocumentResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**Data** | [**AiAnswersKnowledgeDocument**](AiAnswersKnowledgeDocument.md) |  | 
**Meta** | Pointer to [**ResponseMeta**](ResponseMeta.md) |  | [optional] 

## Methods

### NewAiAnswersKnowledgeDocumentResponse

`func NewAiAnswersKnowledgeDocumentResponse(success bool, data AiAnswersKnowledgeDocument, ) *AiAnswersKnowledgeDocumentResponse`

NewAiAnswersKnowledgeDocumentResponse instantiates a new AiAnswersKnowledgeDocumentResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiAnswersKnowledgeDocumentResponseWithDefaults

`func NewAiAnswersKnowledgeDocumentResponseWithDefaults() *AiAnswersKnowledgeDocumentResponse`

NewAiAnswersKnowledgeDocumentResponseWithDefaults instantiates a new AiAnswersKnowledgeDocumentResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *AiAnswersKnowledgeDocumentResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *AiAnswersKnowledgeDocumentResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *AiAnswersKnowledgeDocumentResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetData

`func (o *AiAnswersKnowledgeDocumentResponse) GetData() AiAnswersKnowledgeDocument`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *AiAnswersKnowledgeDocumentResponse) GetDataOk() (*AiAnswersKnowledgeDocument, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *AiAnswersKnowledgeDocumentResponse) SetData(v AiAnswersKnowledgeDocument)`

SetData sets Data field to given value.


### GetMeta

`func (o *AiAnswersKnowledgeDocumentResponse) GetMeta() ResponseMeta`

GetMeta returns the Meta field if non-nil, zero value otherwise.

### GetMetaOk

`func (o *AiAnswersKnowledgeDocumentResponse) GetMetaOk() (*ResponseMeta, bool)`

GetMetaOk returns a tuple with the Meta field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeta

`func (o *AiAnswersKnowledgeDocumentResponse) SetMeta(v ResponseMeta)`

SetMeta sets Meta field to given value.

### HasMeta

`func (o *AiAnswersKnowledgeDocumentResponse) HasMeta() bool`

HasMeta returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


