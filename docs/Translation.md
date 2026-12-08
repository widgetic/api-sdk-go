# Translation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Unique identifier for the translation experiment | [optional] 
**CreatorId** | Pointer to **string** | ID of the user who created this translation | [optional] 
**Name** | Pointer to **string** | Display name for the translation experiment | [optional] 
**Description** | Pointer to **string** | Optional description of the translation experiment | [optional] 
**RootCompositionId** | Pointer to **string** | ID of the original composition being translated | [optional] 
**ProjectId** | Pointer to **string** | The project the translation is filed in: the project of its original composition, and of every language copy. Everyone who can open that project can open the translation. It is set when the translation is created and an edit never changes it; the translation moves with its project when the project is moved to another workspace.  | [optional] 
**ManagedUserId** | Pointer to **NullableString** | The customer of a partner (a managed user) this translation was made for. It is set when the translation is created with the partner&#39;s key and the customer&#39;s header (&#x60;X-Managed-User-Id&#x60; or &#x60;X-Managed-User-External-Id&#x60;), and never changes; null for a translation made without one. In the list of a partner&#39;s own workspace, a translation with no tag of its own shows the customer who made its original composition, when there is one. It is not a field to send: the customer comes from the header.  | [optional] 
**ManagedUserExternalId** | Pointer to **NullableString** | Your own id for that customer (the &#x60;externalId&#x60; you registered it with). Only in the list of a partner&#39;s own workspace. | [optional] 
**RootLanguage** | Pointer to **string** | Original language code of the composition | [optional] 
**Status** | Pointer to **string** | Current status of the translation experiment | [optional] 
**Revision** | Pointer to **int32** | Optimistic concurrency revision; bumped on each person-driven change. | [optional] [readonly] 
**EmbedCode** | Pointer to **string** | Generated embed code for the translation experiment | [optional] 
**SelectedLanguages** | Pointer to **[]string** | Array of language codes included in this experiment | [optional] 
**TotalViews** | Pointer to **int32** | Total number of views across all language variants | [optional] 
**CreatedAt** | Pointer to **time.Time** | When the translation was created | [optional] 
**UpdatedAt** | Pointer to **time.Time** | When the translation was last updated | [optional] 
**Origin** | Pointer to **string** | Whether this translation was created manually or by workspace automation | [optional] 
**SyncStatus** | Pointer to **string** | Reconciliation state when the root composition changes | [optional] 
**LastSyncedAt** | Pointer to **NullableTime** | When language versions were last rebuilt from the root | [optional] 
**Variants** | Pointer to [**[]TranslationVariant**](TranslationVariant.md) | Associated translation variants for each language | [optional] 

## Methods

### NewTranslation

`func NewTranslation() *Translation`

NewTranslation instantiates a new Translation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTranslationWithDefaults

`func NewTranslationWithDefaults() *Translation`

NewTranslationWithDefaults instantiates a new Translation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Translation) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Translation) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Translation) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *Translation) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCreatorId

`func (o *Translation) GetCreatorId() string`

GetCreatorId returns the CreatorId field if non-nil, zero value otherwise.

### GetCreatorIdOk

`func (o *Translation) GetCreatorIdOk() (*string, bool)`

GetCreatorIdOk returns a tuple with the CreatorId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatorId

`func (o *Translation) SetCreatorId(v string)`

SetCreatorId sets CreatorId field to given value.

### HasCreatorId

`func (o *Translation) HasCreatorId() bool`

HasCreatorId returns a boolean if a field has been set.

### GetName

`func (o *Translation) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Translation) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Translation) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *Translation) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *Translation) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *Translation) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *Translation) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *Translation) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetRootCompositionId

`func (o *Translation) GetRootCompositionId() string`

GetRootCompositionId returns the RootCompositionId field if non-nil, zero value otherwise.

### GetRootCompositionIdOk

`func (o *Translation) GetRootCompositionIdOk() (*string, bool)`

GetRootCompositionIdOk returns a tuple with the RootCompositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootCompositionId

`func (o *Translation) SetRootCompositionId(v string)`

SetRootCompositionId sets RootCompositionId field to given value.

### HasRootCompositionId

`func (o *Translation) HasRootCompositionId() bool`

HasRootCompositionId returns a boolean if a field has been set.

### GetProjectId

`func (o *Translation) GetProjectId() string`

GetProjectId returns the ProjectId field if non-nil, zero value otherwise.

### GetProjectIdOk

`func (o *Translation) GetProjectIdOk() (*string, bool)`

GetProjectIdOk returns a tuple with the ProjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProjectId

`func (o *Translation) SetProjectId(v string)`

SetProjectId sets ProjectId field to given value.

### HasProjectId

`func (o *Translation) HasProjectId() bool`

HasProjectId returns a boolean if a field has been set.

### GetManagedUserId

`func (o *Translation) GetManagedUserId() string`

GetManagedUserId returns the ManagedUserId field if non-nil, zero value otherwise.

### GetManagedUserIdOk

`func (o *Translation) GetManagedUserIdOk() (*string, bool)`

GetManagedUserIdOk returns a tuple with the ManagedUserId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserId

`func (o *Translation) SetManagedUserId(v string)`

SetManagedUserId sets ManagedUserId field to given value.

### HasManagedUserId

`func (o *Translation) HasManagedUserId() bool`

HasManagedUserId returns a boolean if a field has been set.

### SetManagedUserIdNil

`func (o *Translation) SetManagedUserIdNil(b bool)`

 SetManagedUserIdNil sets the value for ManagedUserId to be an explicit nil

### UnsetManagedUserId
`func (o *Translation) UnsetManagedUserId()`

UnsetManagedUserId ensures that no value is present for ManagedUserId, not even an explicit nil
### GetManagedUserExternalId

`func (o *Translation) GetManagedUserExternalId() string`

GetManagedUserExternalId returns the ManagedUserExternalId field if non-nil, zero value otherwise.

### GetManagedUserExternalIdOk

`func (o *Translation) GetManagedUserExternalIdOk() (*string, bool)`

GetManagedUserExternalIdOk returns a tuple with the ManagedUserExternalId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManagedUserExternalId

`func (o *Translation) SetManagedUserExternalId(v string)`

SetManagedUserExternalId sets ManagedUserExternalId field to given value.

### HasManagedUserExternalId

`func (o *Translation) HasManagedUserExternalId() bool`

HasManagedUserExternalId returns a boolean if a field has been set.

### SetManagedUserExternalIdNil

`func (o *Translation) SetManagedUserExternalIdNil(b bool)`

 SetManagedUserExternalIdNil sets the value for ManagedUserExternalId to be an explicit nil

### UnsetManagedUserExternalId
`func (o *Translation) UnsetManagedUserExternalId()`

UnsetManagedUserExternalId ensures that no value is present for ManagedUserExternalId, not even an explicit nil
### GetRootLanguage

`func (o *Translation) GetRootLanguage() string`

GetRootLanguage returns the RootLanguage field if non-nil, zero value otherwise.

### GetRootLanguageOk

`func (o *Translation) GetRootLanguageOk() (*string, bool)`

GetRootLanguageOk returns a tuple with the RootLanguage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRootLanguage

`func (o *Translation) SetRootLanguage(v string)`

SetRootLanguage sets RootLanguage field to given value.

### HasRootLanguage

`func (o *Translation) HasRootLanguage() bool`

HasRootLanguage returns a boolean if a field has been set.

### GetStatus

`func (o *Translation) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Translation) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Translation) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *Translation) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetRevision

`func (o *Translation) GetRevision() int32`

GetRevision returns the Revision field if non-nil, zero value otherwise.

### GetRevisionOk

`func (o *Translation) GetRevisionOk() (*int32, bool)`

GetRevisionOk returns a tuple with the Revision field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRevision

`func (o *Translation) SetRevision(v int32)`

SetRevision sets Revision field to given value.

### HasRevision

`func (o *Translation) HasRevision() bool`

HasRevision returns a boolean if a field has been set.

### GetEmbedCode

`func (o *Translation) GetEmbedCode() string`

GetEmbedCode returns the EmbedCode field if non-nil, zero value otherwise.

### GetEmbedCodeOk

`func (o *Translation) GetEmbedCodeOk() (*string, bool)`

GetEmbedCodeOk returns a tuple with the EmbedCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedCode

`func (o *Translation) SetEmbedCode(v string)`

SetEmbedCode sets EmbedCode field to given value.

### HasEmbedCode

`func (o *Translation) HasEmbedCode() bool`

HasEmbedCode returns a boolean if a field has been set.

### GetSelectedLanguages

`func (o *Translation) GetSelectedLanguages() []string`

GetSelectedLanguages returns the SelectedLanguages field if non-nil, zero value otherwise.

### GetSelectedLanguagesOk

`func (o *Translation) GetSelectedLanguagesOk() (*[]string, bool)`

GetSelectedLanguagesOk returns a tuple with the SelectedLanguages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSelectedLanguages

`func (o *Translation) SetSelectedLanguages(v []string)`

SetSelectedLanguages sets SelectedLanguages field to given value.

### HasSelectedLanguages

`func (o *Translation) HasSelectedLanguages() bool`

HasSelectedLanguages returns a boolean if a field has been set.

### GetTotalViews

`func (o *Translation) GetTotalViews() int32`

GetTotalViews returns the TotalViews field if non-nil, zero value otherwise.

### GetTotalViewsOk

`func (o *Translation) GetTotalViewsOk() (*int32, bool)`

GetTotalViewsOk returns a tuple with the TotalViews field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTotalViews

`func (o *Translation) SetTotalViews(v int32)`

SetTotalViews sets TotalViews field to given value.

### HasTotalViews

`func (o *Translation) HasTotalViews() bool`

HasTotalViews returns a boolean if a field has been set.

### GetCreatedAt

`func (o *Translation) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Translation) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Translation) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *Translation) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetUpdatedAt

`func (o *Translation) GetUpdatedAt() time.Time`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *Translation) GetUpdatedAtOk() (*time.Time, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *Translation) SetUpdatedAt(v time.Time)`

SetUpdatedAt sets UpdatedAt field to given value.

### HasUpdatedAt

`func (o *Translation) HasUpdatedAt() bool`

HasUpdatedAt returns a boolean if a field has been set.

### GetOrigin

`func (o *Translation) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *Translation) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *Translation) SetOrigin(v string)`

SetOrigin sets Origin field to given value.

### HasOrigin

`func (o *Translation) HasOrigin() bool`

HasOrigin returns a boolean if a field has been set.

### GetSyncStatus

`func (o *Translation) GetSyncStatus() string`

GetSyncStatus returns the SyncStatus field if non-nil, zero value otherwise.

### GetSyncStatusOk

`func (o *Translation) GetSyncStatusOk() (*string, bool)`

GetSyncStatusOk returns a tuple with the SyncStatus field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSyncStatus

`func (o *Translation) SetSyncStatus(v string)`

SetSyncStatus sets SyncStatus field to given value.

### HasSyncStatus

`func (o *Translation) HasSyncStatus() bool`

HasSyncStatus returns a boolean if a field has been set.

### GetLastSyncedAt

`func (o *Translation) GetLastSyncedAt() time.Time`

GetLastSyncedAt returns the LastSyncedAt field if non-nil, zero value otherwise.

### GetLastSyncedAtOk

`func (o *Translation) GetLastSyncedAtOk() (*time.Time, bool)`

GetLastSyncedAtOk returns a tuple with the LastSyncedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSyncedAt

`func (o *Translation) SetLastSyncedAt(v time.Time)`

SetLastSyncedAt sets LastSyncedAt field to given value.

### HasLastSyncedAt

`func (o *Translation) HasLastSyncedAt() bool`

HasLastSyncedAt returns a boolean if a field has been set.

### SetLastSyncedAtNil

`func (o *Translation) SetLastSyncedAtNil(b bool)`

 SetLastSyncedAtNil sets the value for LastSyncedAt to be an explicit nil

### UnsetLastSyncedAt
`func (o *Translation) UnsetLastSyncedAt()`

UnsetLastSyncedAt ensures that no value is present for LastSyncedAt, not even an explicit nil
### GetVariants

`func (o *Translation) GetVariants() []TranslationVariant`

GetVariants returns the Variants field if non-nil, zero value otherwise.

### GetVariantsOk

`func (o *Translation) GetVariantsOk() (*[]TranslationVariant, bool)`

GetVariantsOk returns a tuple with the Variants field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVariants

`func (o *Translation) SetVariants(v []TranslationVariant)`

SetVariants sets Variants field to given value.

### HasVariants

`func (o *Translation) HasVariants() bool`

HasVariants returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


