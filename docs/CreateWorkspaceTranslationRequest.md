# CreateWorkspaceTranslationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**RootCompositionId** | Pointer to **string** | The composition to translate (needed). It must be one the credential may use; for a call made for one managed user (&#x60;X-Managed-User-Id&#x60;), one of that customer&#39;s own compositions. | [optional] 
**RootLanguage** | Pointer to **string** | The language the composition is written in (needed) | [optional] 
**SelectedLanguages** | Pointer to **[]string** | The languages to make a copy in, one translated copy for each (needed) | [optional] 
**ProjectId** | Pointer to **string** | The project to file the translation in. Left out, the translation goes in the project of the composition it translates (a composition is in one project); sent, it must be that same project, or the call is refused with 400 and &#x60;PROJECT_MISMATCH&#x60;. You must be able to edit that project: 403 &#x60;PROJECT_READ_ONLY&#x60; when you can only look at it, 404 &#x60;PROJECT_NOT_FOUND&#x60; when you are not part of it or it is in another workspace. The copy made for each language is in the same project.  | [optional] 

## Methods

### NewCreateWorkspaceTranslationRequest

`func NewCreateWorkspaceTranslationRequest(name string, ) *CreateWorkspaceTranslationRequest`

NewCreateWorkspaceTranslationRequest instantiates a new CreateWorkspaceTranslationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateWorkspaceTranslationRequestWithDefaults

`func NewCreateWorkspaceTranslationRequestWithDefaults() *CreateWorkspaceTranslationRequest`

NewCreateWorkspaceTranslationRequestWithDefaults instantiates a new CreateWorkspaceTranslationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *CreateWorkspaceTranslationRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *CreateWorkspaceTranslationRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *CreateWorkspaceTranslationRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *CreateWorkspaceTranslationRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *CreateWorkspaceTranslationRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *CreateWorkspaceTranslationRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *CreateWorkspaceTranslationRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetRootCompositionId

`func (o *CreateWorkspaceTranslationRequest) GetRootCompositionId() string`

GetRootCompositionId returns the RootCompositionId field if non-nil, zero value otherwise.

### GetRootCompositionIdOk

`func (o *CreateWorkspaceTranslationRequest) GetRootCompositionIdOk() (*string, bool)`

GetRootCompositionIdOk returns a tuple with the RootCompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootCompositionId

`func (o *CreateWorkspaceTranslationRequest) SetRootCompositionId(v string)`

SetRootCompositionId sets RootCompositionId field to given value.

### HasRootCompositionId

`func (o *CreateWorkspaceTranslationRequest) HasRootCompositionId() bool`

HasRootCompositionId returns a boolean if a field has been set.

### GetRootLanguage

`func (o *CreateWorkspaceTranslationRequest) GetRootLanguage() string`

GetRootLanguage returns the RootLanguage field if non-nil, zero value otherwise.

### GetRootLanguageOk

`func (o *CreateWorkspaceTranslationRequest) GetRootLanguageOk() (*string, bool)`

GetRootLanguageOk returns a tuple with the RootLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootLanguage

`func (o *CreateWorkspaceTranslationRequest) SetRootLanguage(v string)`

SetRootLanguage sets RootLanguage field to given value.

### HasRootLanguage

`func (o *CreateWorkspaceTranslationRequest) HasRootLanguage() bool`

HasRootLanguage returns a boolean if a field has been set.

### GetSelectedLanguages

`func (o *CreateWorkspaceTranslationRequest) GetSelectedLanguages() []string`

GetSelectedLanguages returns the SelectedLanguages field if non-nil, zero value otherwise.

### GetSelectedLanguagesOk

`func (o *CreateWorkspaceTranslationRequest) GetSelectedLanguagesOk() (*[]string, bool)`

GetSelectedLanguagesOk returns a tuple with the SelectedLanguages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedLanguages

`func (o *CreateWorkspaceTranslationRequest) SetSelectedLanguages(v []string)`

SetSelectedLanguages sets SelectedLanguages field to given value.

### HasSelectedLanguages

`func (o *CreateWorkspaceTranslationRequest) HasSelectedLanguages() bool`

HasSelectedLanguages returns a boolean if a field has been set.

### GetProjectId

`func (o *CreateWorkspaceTranslationRequest) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *CreateWorkspaceTranslationRequest) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *CreateWorkspaceTranslationRequest) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *CreateWorkspaceTranslationRequest) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


