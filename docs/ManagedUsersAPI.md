# \ManagedUsersAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CopyPresetForManagedUser**](ManagedUsersAPI.md#CopyPresetForManagedUser) | **Post** /managed-users/{id}/presets/{key}/copy | Give a managed user a copy of one of your presets
[**CreateCompositionFromPreset**](ManagedUsersAPI.md#CreateCompositionFromPreset) | **Post** /managed-users/{id}/presets/{key}/composition | Create a composition from one of your presets in one call
[**CreateManagedUser**](ManagedUsersAPI.md#CreateManagedUser) | **Post** /managed-users | Create Managed User
[**CreateManagedUserEditorSession**](ManagedUsersAPI.md#CreateManagedUserEditorSession) | **Post** /managed-users/{id}/editor-sessions | Create an editor session for a managed user
[**DeleteManagedUser**](ManagedUsersAPI.md#DeleteManagedUser) | **Delete** /managed-users/{id} | Delete Managed User
[**GetAllManagedUsers**](ManagedUsersAPI.md#GetAllManagedUsers) | **Get** /managed-users | Get Managed Users
[**GetManagedUserById**](ManagedUsersAPI.md#GetManagedUserById) | **Get** /managed-users/{id} | Get Managed User By ID
[**GetManagedUserDesignDefaults**](ManagedUsersAPI.md#GetManagedUserDesignDefaults) | **Get** /managed-users/{id}/design-defaults | Read design defaults for one managed user
[**GetManagedUserLimits**](ManagedUsersAPI.md#GetManagedUserLimits) | **Get** /managed-users/{id}/limits | Read monthly credit cap and usage for one managed user
[**GetManagedUserStorageUsage**](ManagedUsersAPI.md#GetManagedUserStorageUsage) | **Get** /managed-users/{id}/storage-usage | Storage used by one managed user&#39;s uploads
[**GetManagedUserUsage**](ManagedUsersAPI.md#GetManagedUserUsage) | **Get** /managed-users/{id}/usage | What a managed user&#39;s editor sessions spent
[**GetManagedUsersByManagerId**](ManagedUsersAPI.md#GetManagedUsersByManagerId) | **Get** /users/{managerId}/managed-users | Get Managed Users By Manager
[**ListManagedUserEntries**](ManagedUsersAPI.md#ListManagedUserEntries) | **Get** /managed-users/{id}/entries | List entries across a managed user&#39;s compositions
[**RevokeManagedUserEditorSession**](ManagedUsersAPI.md#RevokeManagedUserEditorSession) | **Delete** /managed-users/{id}/editor-sessions/{sessionId} | End one editor session of a managed user
[**RevokeManagedUserEditorSessions**](ManagedUsersAPI.md#RevokeManagedUserEditorSessions) | **Delete** /managed-users/{id}/editor-sessions | End every editor session of a managed user
[**SetManagedUserDesignDefaults**](ManagedUsersAPI.md#SetManagedUserDesignDefaults) | **Put** /managed-users/{id}/design-defaults | Set or clear design defaults for one managed user
[**SetManagedUserLimits**](ManagedUsersAPI.md#SetManagedUserLimits) | **Put** /managed-users/{id}/limits | Set or clear the monthly credit cap for one managed user
[**UpdateManagedUser**](ManagedUsersAPI.md#UpdateManagedUser) | **Put** /managed-users/{id} | Update Managed User



## CopyPresetForManagedUser

> PartnerPresetCopyResponse CopyPresetForManagedUser(ctx, id, key).IdempotencyKey(idempotencyKey).CopyPartnerPresetRequest(copyPartnerPresetRequest).Execute()

Give a managed user a copy of one of your presets



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The managed user to give the copy to (Widgetic's id for the user)
	key := "key_example" // string | The key of the preset to copy
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	copyPartnerPresetRequest := *openapiclient.NewCopyPartnerPresetRequest() // CopyPartnerPresetRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.CopyPresetForManagedUser(context.Background(), id, key).IdempotencyKey(idempotencyKey).CopyPartnerPresetRequest(copyPartnerPresetRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.CopyPresetForManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CopyPresetForManagedUser`: PartnerPresetCopyResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.CopyPresetForManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The managed user to give the copy to (Widgetic&#39;s id for the user) | 
**key** | **string** | The key of the preset to copy | 

### Other Parameters

Other parameters are passed through a pointer to a apiCopyPresetForManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **copyPartnerPresetRequest** | [**CopyPartnerPresetRequest**](CopyPartnerPresetRequest.md) |  | 

### Return type

[**PartnerPresetCopyResponse**](PartnerPresetCopyResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateCompositionFromPreset

> CompositionResponse CreateCompositionFromPreset(ctx, id, key).IdempotencyKey(idempotencyKey).CreateCompositionFromPresetRequest(createCompositionFromPresetRequest).Execute()

Create a composition from one of your presets in one call



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	key := "key_example" // string | 
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	createCompositionFromPresetRequest := *openapiclient.NewCreateCompositionFromPresetRequest("Name_example") // CreateCompositionFromPresetRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.CreateCompositionFromPreset(context.Background(), id, key).IdempotencyKey(idempotencyKey).CreateCompositionFromPresetRequest(createCompositionFromPresetRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.CreateCompositionFromPreset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateCompositionFromPreset`: CompositionResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.CreateCompositionFromPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 
**key** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateCompositionFromPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **createCompositionFromPresetRequest** | [**CreateCompositionFromPresetRequest**](CreateCompositionFromPresetRequest.md) |  | 

### Return type

[**CompositionResponse**](CompositionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateManagedUser

> ManagedUserResponse CreateManagedUser(ctx).IdempotencyKey(idempotencyKey).CreateManagedUserRequest(createManagedUserRequest).Execute()

Create Managed User



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	createManagedUserRequest := *openapiclient.NewCreateManagedUserRequest("external-user-123") // CreateManagedUserRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.CreateManagedUser(context.Background()).IdempotencyKey(idempotencyKey).CreateManagedUserRequest(createManagedUserRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.CreateManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateManagedUser`: ManagedUserResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.CreateManagedUser`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **createManagedUserRequest** | [**CreateManagedUserRequest**](CreateManagedUserRequest.md) |  | 

### Return type

[**ManagedUserResponse**](ManagedUserResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateManagedUserEditorSession

> EditorSessionResponse CreateManagedUserEditorSession(ctx, id).CreateEditorSessionRequest(createEditorSessionRequest).Execute()

Create an editor session for a managed user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The managed user the session is for (Widgetic's id for the user)
	createEditorSessionRequest := *openapiclient.NewCreateEditorSessionRequest([]string{"Surfaces_example"}) // CreateEditorSessionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.CreateManagedUserEditorSession(context.Background(), id).CreateEditorSessionRequest(createEditorSessionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.CreateManagedUserEditorSession``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateManagedUserEditorSession`: EditorSessionResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.CreateManagedUserEditorSession`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The managed user the session is for (Widgetic&#39;s id for the user) | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateManagedUserEditorSessionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **createEditorSessionRequest** | [**CreateEditorSessionRequest**](CreateEditorSessionRequest.md) |  | 

### Return type

[**EditorSessionResponse**](EditorSessionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteManagedUser

> ManagedUserRemovalResponse DeleteManagedUser(ctx, id).Execute()

Delete Managed User



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | ID of the managed user to delete

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.DeleteManagedUser(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.DeleteManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteManagedUser`: ManagedUserRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.DeleteManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the managed user to delete | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedUserRemovalResponse**](ManagedUserRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAllManagedUsers

> GetAllManagedUsers200Response GetAllManagedUsers(ctx).Page(page).Size(size).Sort(sort).Search(search).Cursor(cursor).Include(include).ExternalId(externalId).Execute()

Get Managed Users



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	page := int32(56) // int32 | Page number for pagination (optional) (default to 1)
	size := int32(56) // int32 | Number of items per page (optional) (default to 10)
	sort := "sort_example" // string | Sort field and direction, `<field>:<asc|desc>`. The field is `createdAt`, `updatedAt`, `externalId` or `lastActivityAt` (the snake_case spellings `created_at`, `updated_at`, `external_id` and `last_activity_at` work too); `asc` or `desc` alone sorts by `createdAt`. Any other field is a 400. (optional) (default to "createdAt:desc")
	search := "search_example" // string | Text the managed user's `externalId`, name or email contains, in upper or lower case. Cut to 100 characters. Empty: no search. (optional)
	cursor := "cursor_example" // string | Where the page before ended: the `nextCursor` that page answered. A request with a cursor returns the page that follows it and ignores `page`. The cursor is made for one `sort` and one `search`; use it with the same ones (a cursor made for another sort is a 400). (optional)
	include := "include_example" // string | `counts` adds what each managed user has made (`counts`: widgets, compositions, workflows) to every row of the page. (optional)
	externalId := "externalId_example" // string | Only the managed user registered with this `externalId`, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (`meta.total` is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetAllManagedUsers(context.Background()).Page(page).Size(size).Sort(sort).Search(search).Cursor(cursor).Include(include).ExternalId(externalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetAllManagedUsers``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllManagedUsers`: GetAllManagedUsers200Response
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetAllManagedUsers`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAllManagedUsersRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int32** | Page number for pagination | [default to 1]
 **size** | **int32** | Number of items per page | [default to 10]
 **sort** | **string** | Sort field and direction, &#x60;&lt;field&gt;:&lt;asc|desc&gt;&#x60;. The field is &#x60;createdAt&#x60;, &#x60;updatedAt&#x60;, &#x60;externalId&#x60; or &#x60;lastActivityAt&#x60; (the snake_case spellings &#x60;created_at&#x60;, &#x60;updated_at&#x60;, &#x60;external_id&#x60; and &#x60;last_activity_at&#x60; work too); &#x60;asc&#x60; or &#x60;desc&#x60; alone sorts by &#x60;createdAt&#x60;. Any other field is a 400. | [default to &quot;createdAt:desc&quot;]
 **search** | **string** | Text the managed user&#39;s &#x60;externalId&#x60;, name or email contains, in upper or lower case. Cut to 100 characters. Empty: no search. | 
 **cursor** | **string** | Where the page before ended: the &#x60;nextCursor&#x60; that page answered. A request with a cursor returns the page that follows it and ignores &#x60;page&#x60;. The cursor is made for one &#x60;sort&#x60; and one &#x60;search&#x60;; use it with the same ones (a cursor made for another sort is a 400). | 
 **include** | **string** | &#x60;counts&#x60; adds what each managed user has made (&#x60;counts&#x60;: widgets, compositions, workflows) to every row of the page. | 
 **externalId** | **string** | Only the managed user registered with this &#x60;externalId&#x60;, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (&#x60;meta.total&#x60; is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone. | 

### Return type

[**GetAllManagedUsers200Response**](GetAllManagedUsers200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetManagedUserById

> ManagedUserResponse GetManagedUserById(ctx, id).Execute()

Get Managed User By ID



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | ID of the managed user to retrieve

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetManagedUserById(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetManagedUserById``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetManagedUserById`: ManagedUserResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetManagedUserById`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the managed user to retrieve | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetManagedUserByIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedUserResponse**](ManagedUserResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetManagedUserDesignDefaults

> DesignDefaultsResponse GetManagedUserDesignDefaults(ctx, id).Execute()

Read design defaults for one managed user

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetManagedUserDesignDefaults(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetManagedUserDesignDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetManagedUserDesignDefaults`: DesignDefaultsResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetManagedUserDesignDefaults`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetManagedUserDesignDefaultsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DesignDefaultsResponse**](DesignDefaultsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetManagedUserLimits

> ManagedUserLimitsResponse GetManagedUserLimits(ctx, id).Execute()

Read monthly credit cap and usage for one managed user

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetManagedUserLimits(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetManagedUserLimits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetManagedUserLimits`: ManagedUserLimitsResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetManagedUserLimits`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetManagedUserLimitsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedUserLimitsResponse**](ManagedUserLimitsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetManagedUserStorageUsage

> GetManagedUserStorageUsage200Response GetManagedUserStorageUsage(ctx, id).Execute()

Storage used by one managed user's uploads

### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetManagedUserStorageUsage(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetManagedUserStorageUsage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetManagedUserStorageUsage`: GetManagedUserStorageUsage200Response
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetManagedUserStorageUsage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetManagedUserStorageUsageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetManagedUserStorageUsage200Response**](GetManagedUserStorageUsage200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetManagedUserUsage

> ManagedUserUsageResponse GetManagedUserUsage(ctx, id).StartDate(startDate).EndDate(endDate).Execute()

What a managed user's editor sessions spent



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The managed user whose usage you want (Widgetic's id for the user)
	startDate := "startDate_example" // string | Start of the period, included: an ISO 8601 date (`2026-10-01`) or date-time with its offset (`2026-10-01T08:00:00Z`). Default: 30 days before `endDate`.  (optional)
	endDate := "endDate_example" // string | End of the period, not included, in the same forms. Default: now. It must be after `startDate`, by at most 366 days.  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetManagedUserUsage(context.Background(), id).StartDate(startDate).EndDate(endDate).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetManagedUserUsage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetManagedUserUsage`: ManagedUserUsageResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetManagedUserUsage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The managed user whose usage you want (Widgetic&#39;s id for the user) | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetManagedUserUsageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **string** | Start of the period, included: an ISO 8601 date (&#x60;2026-10-01&#x60;) or date-time with its offset (&#x60;2026-10-01T08:00:00Z&#x60;). Default: 30 days before &#x60;endDate&#x60;.  | 
 **endDate** | **string** | End of the period, not included, in the same forms. Default: now. It must be after &#x60;startDate&#x60;, by at most 366 days.  | 

### Return type

[**ManagedUserUsageResponse**](ManagedUserUsageResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetManagedUsersByManagerId

> GetManagedUsersByManagerIdResponse GetManagedUsersByManagerId(ctx, managerId).Page(page).Size(size).Sort(sort).ExternalId(externalId).Execute()

Get Managed Users By Manager



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	managerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | ID of the manager
	page := int32(56) // int32 | Page number for pagination (optional) (default to 1)
	size := int32(56) // int32 | Number of items per page (optional) (default to 10)
	sort := "sort_example" // string | Sort field and direction, `<field>:<asc|desc>`. The field is `createdAt`, `updatedAt` or `externalId` (the snake_case spellings `created_at`, `updated_at` and `external_id` work too); `asc` or `desc` alone sorts by `createdAt`. Any other field is a 400. (optional) (default to "createdAt:desc")
	externalId := "externalId_example" // string | Only the managed user registered with this `externalId`, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (`total` is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.GetManagedUsersByManagerId(context.Background(), managerId).Page(page).Size(size).Sort(sort).ExternalId(externalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.GetManagedUsersByManagerId``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetManagedUsersByManagerId`: GetManagedUsersByManagerIdResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.GetManagedUsersByManagerId`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**managerId** | **string** | ID of the manager | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetManagedUsersByManagerIdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **page** | **int32** | Page number for pagination | [default to 1]
 **size** | **int32** | Number of items per page | [default to 10]
 **sort** | **string** | Sort field and direction, &#x60;&lt;field&gt;:&lt;asc|desc&gt;&#x60;. The field is &#x60;createdAt&#x60;, &#x60;updatedAt&#x60; or &#x60;externalId&#x60; (the snake_case spellings &#x60;created_at&#x60;, &#x60;updated_at&#x60; and &#x60;external_id&#x60; work too); &#x60;asc&#x60; or &#x60;desc&#x60; alone sorts by &#x60;createdAt&#x60;. Any other field is a 400. | [default to &quot;createdAt:desc&quot;]
 **externalId** | **string** | Only the managed user registered with this &#x60;externalId&#x60;, your own identifier for the user. The match is exact: the same letters in the same case. The list holds that user, or is empty (&#x60;total&#x60; is 0) when none of yours has this id. Send it once, and not empty: a repeated or an empty value is a 400, never a list of everyone. | 

### Return type

[**GetManagedUsersByManagerIdResponse**](GetManagedUsersByManagerIdResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListManagedUserEntries

> ManagedUserEntriesPageSuccess ListManagedUserEntries(ctx, id).CompositionId(compositionId).Table(table).Limit(limit).Order(order).Since(since).Until(until).Cursor(cursor).Context(context).Filter(filter).Execute()

List entries across a managed user's compositions



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
	table := "table_example" // string |  (optional)
	limit := int32(56) // int32 |  (optional) (default to 25)
	order := "order_example" // string | `desc` (the default) lists the newest entry first, `asc` the oldest. Entries are sorted by their time, then by their id (compared as text, byte by byte) in the same direction, so the order of two entries made at the same instant is always the same; an entry with no time counts as the oldest. A table with no time column is sorted by its id. The managed-user feed sorts by time, then by composition id, table and id.  (optional) (default to "desc")
	since := time.Now() // time.Time | Only entries made at this time or later: `since` is INCLUSIVE (an entry made at exactly `since` is returned). A date and time with an offset, such as `2026-10-01T00:00:00Z`; anything else answers 400 `INVALID_SINCE`. An entry with no time never matches, and a table with no time column answers 400 `ENTRY_TABLE_HAS_NO_TIME`.  (optional)
	until := time.Now() // time.Time | Only entries made before this time: `until` is EXCLUSIVE (an entry made at exactly `until` is NOT returned), so `since=A&until=B` followed by `since=B&until=C` counts every entry once. Same form and same refusals as `since` (400 `INVALID_UNTIL`).  (optional)
	cursor := "cursor_example" // string |  (optional)
	context := map[string]string{"key": map[string]string{"key": "Inner_example"}} // map[string]string | Host context filters as `context[key]=value` (max 5 keys, counting dotted `context.key` too). Use `column.<name>=value` for columns whose names collide with reserved parameters. (optional)
	filter := map[string]string{"key": map[string]string{"key": "Inner_example"}} // map[string]string | Column filters as `filter[columnName]=value` (same meaning as bare `columnName=value` or `column.columnName=value`; max 10 column filters counting all spellings). A plain `filter=value` still filters a column named `filter`. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.ListManagedUserEntries(context.Background(), id).CompositionId(compositionId).Table(table).Limit(limit).Order(order).Since(since).Until(until).Cursor(cursor).Context(context).Filter(filter).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.ListManagedUserEntries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListManagedUserEntries`: ManagedUserEntriesPageSuccess
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.ListManagedUserEntries`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListManagedUserEntriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **compositionId** | **string** |  | 
 **table** | **string** |  | 
 **limit** | **int32** |  | [default to 25]
 **order** | **string** | &#x60;desc&#x60; (the default) lists the newest entry first, &#x60;asc&#x60; the oldest. Entries are sorted by their time, then by their id (compared as text, byte by byte) in the same direction, so the order of two entries made at the same instant is always the same; an entry with no time counts as the oldest. A table with no time column is sorted by its id. The managed-user feed sorts by time, then by composition id, table and id.  | [default to &quot;desc&quot;]
 **since** | **time.Time** | Only entries made at this time or later: &#x60;since&#x60; is INCLUSIVE (an entry made at exactly &#x60;since&#x60; is returned). A date and time with an offset, such as &#x60;2026-10-01T00:00:00Z&#x60;; anything else answers 400 &#x60;INVALID_SINCE&#x60;. An entry with no time never matches, and a table with no time column answers 400 &#x60;ENTRY_TABLE_HAS_NO_TIME&#x60;.  | 
 **until** | **time.Time** | Only entries made before this time: &#x60;until&#x60; is EXCLUSIVE (an entry made at exactly &#x60;until&#x60; is NOT returned), so &#x60;since&#x3D;A&amp;until&#x3D;B&#x60; followed by &#x60;since&#x3D;B&amp;until&#x3D;C&#x60; counts every entry once. Same form and same refusals as &#x60;since&#x60; (400 &#x60;INVALID_UNTIL&#x60;).  | 
 **cursor** | **string** |  | 
 **context** | **map[string]map[string]string** | Host context filters as &#x60;context[key]&#x3D;value&#x60; (max 5 keys, counting dotted &#x60;context.key&#x60; too). Use &#x60;column.&lt;name&gt;&#x3D;value&#x60; for columns whose names collide with reserved parameters. | 
 **filter** | **map[string]map[string]string** | Column filters as &#x60;filter[columnName]&#x3D;value&#x60; (same meaning as bare &#x60;columnName&#x3D;value&#x60; or &#x60;column.columnName&#x3D;value&#x60;; max 10 column filters counting all spellings). A plain &#x60;filter&#x3D;value&#x60; still filters a column named &#x60;filter&#x60;. | 

### Return type

[**ManagedUserEntriesPageSuccess**](ManagedUserEntriesPageSuccess.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RevokeManagedUserEditorSession

> ManagedUserRemovalResponse RevokeManagedUserEditorSession(ctx, id, sessionId).Execute()

End one editor session of a managed user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The managed user the session is for
	sessionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The `sessionId` of the session, from `createManagedUserEditorSession`

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.RevokeManagedUserEditorSession(context.Background(), id, sessionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.RevokeManagedUserEditorSession``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RevokeManagedUserEditorSession`: ManagedUserRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.RevokeManagedUserEditorSession`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The managed user the session is for | 
**sessionId** | **string** | The &#x60;sessionId&#x60; of the session, from &#x60;createManagedUserEditorSession&#x60; | 

### Other Parameters

Other parameters are passed through a pointer to a apiRevokeManagedUserEditorSessionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ManagedUserRemovalResponse**](ManagedUserRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RevokeManagedUserEditorSessions

> RevokeManagedUserEditorSessionsResponse RevokeManagedUserEditorSessions(ctx, id).Execute()

End every editor session of a managed user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The managed user whose sessions end

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.RevokeManagedUserEditorSessions(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.RevokeManagedUserEditorSessions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RevokeManagedUserEditorSessions`: RevokeManagedUserEditorSessionsResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.RevokeManagedUserEditorSessions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The managed user whose sessions end | 

### Other Parameters

Other parameters are passed through a pointer to a apiRevokeManagedUserEditorSessionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**RevokeManagedUserEditorSessionsResponse**](RevokeManagedUserEditorSessionsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetManagedUserDesignDefaults

> DesignDefaultsResponse SetManagedUserDesignDefaults(ctx, id).SetPartnerDesignDefaultsRequest(setPartnerDesignDefaultsRequest).Execute()

Set or clear design defaults for one managed user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	setPartnerDesignDefaultsRequest := *openapiclient.NewSetPartnerDesignDefaultsRequest(map[string]interface{}(123)) // SetPartnerDesignDefaultsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.SetManagedUserDesignDefaults(context.Background(), id).SetPartnerDesignDefaultsRequest(setPartnerDesignDefaultsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.SetManagedUserDesignDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetManagedUserDesignDefaults`: DesignDefaultsResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.SetManagedUserDesignDefaults`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetManagedUserDesignDefaultsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **setPartnerDesignDefaultsRequest** | [**SetPartnerDesignDefaultsRequest**](SetPartnerDesignDefaultsRequest.md) |  | 

### Return type

[**DesignDefaultsResponse**](DesignDefaultsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetManagedUserLimits

> ManagedUserLimitsResponse SetManagedUserLimits(ctx, id).SetManagedUserLimitsRequest(setManagedUserLimitsRequest).Execute()

Set or clear the monthly credit cap for one managed user



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	setManagedUserLimitsRequest := *openapiclient.NewSetManagedUserLimitsRequest(NullableInt32(123)) // SetManagedUserLimitsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.SetManagedUserLimits(context.Background(), id).SetManagedUserLimitsRequest(setManagedUserLimitsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.SetManagedUserLimits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetManagedUserLimits`: ManagedUserLimitsResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.SetManagedUserLimits`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetManagedUserLimitsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **setManagedUserLimitsRequest** | [**SetManagedUserLimitsRequest**](SetManagedUserLimitsRequest.md) |  | 

### Return type

[**ManagedUserLimitsResponse**](ManagedUserLimitsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateManagedUser

> ManagedUserResponse UpdateManagedUser(ctx, id).IdempotencyKey(idempotencyKey).UpdateManagedUser(updateManagedUser).Execute()

Update Managed User



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/widgetic/api-sdk-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | ID of the managed user to update
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	updateManagedUser := *openapiclient.NewUpdateManagedUser() // UpdateManagedUser | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ManagedUsersAPI.UpdateManagedUser(context.Background(), id).IdempotencyKey(idempotencyKey).UpdateManagedUser(updateManagedUser).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ManagedUsersAPI.UpdateManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateManagedUser`: ManagedUserResponse
	fmt.Fprintf(os.Stdout, "Response from `ManagedUsersAPI.UpdateManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | ID of the managed user to update | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **updateManagedUser** | [**UpdateManagedUser**](UpdateManagedUser.md) |  | 

### Return type

[**ManagedUserResponse**](ManagedUserResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

