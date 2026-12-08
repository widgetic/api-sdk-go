# \UploadsAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteUpload**](UploadsAPI.md#DeleteUpload) | **Delete** /uploads/{id} | Delete an upload
[**GetUpload**](UploadsAPI.md#GetUpload) | **Get** /uploads/{id} | Get an upload by id
[**GetUploadLimits**](UploadsAPI.md#GetUploadLimits) | **Get** /uploads/limits | Upload size limits and accepted file types
[**ListUploads**](UploadsAPI.md#ListUploads) | **Get** /uploads | List the files of your projects
[**RemoveUploadManagedUser**](UploadsAPI.md#RemoveUploadManagedUser) | **Delete** /uploads/{id}/managed-user | Take an upload&#39;s managed user label off
[**SetUploadManagedUser**](UploadsAPI.md#SetUploadManagedUser) | **Put** /uploads/{id}/managed-user | Move an upload to another managed user
[**UploadFile**](UploadsAPI.md#UploadFile) | **Post** /uploads | Upload a file



## DeleteUpload

> DeleteUpload200Response DeleteUpload(ctx, id).Execute()

Delete an upload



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
	resp, r, err := apiClient.UploadsAPI.DeleteUpload(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.DeleteUpload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteUpload`: DeleteUpload200Response
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.DeleteUpload`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteUploadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**DeleteUpload200Response**](DeleteUpload200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUpload

> UploadResponse GetUpload(ctx, id).Execute()

Get an upload by id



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
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The upload to read

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadsAPI.GetUpload(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.GetUpload``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUpload`: UploadResponse
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.GetUpload`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The upload to read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUploadRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**UploadResponse**](UploadResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUploadLimits

> UploadLimitsResponse GetUploadLimits(ctx).Execute()

Upload size limits and accepted file types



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadsAPI.GetUploadLimits(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.GetUploadLimits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUploadLimits`: UploadLimitsResponse
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.GetUploadLimits`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetUploadLimitsRequest struct via the builder pattern


### Return type

[**UploadLimitsResponse**](UploadLimitsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListUploads

> ListUploads200Response ListUploads(ctx).Limit(limit).ProjectId(projectId).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Execute()

List the files of your projects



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
	limit := int32(56) // int32 | Maximum number of files to return (optional) (default to 50)
	projectId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | List only the files of this project. Without it the list covers every project the caller can open in the workspace. (optional)
	managedUserId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | List only the files uploaded for this managed user (Widgetic's id for the user), which are in the customer's own project; the list covers that project when this is sent. Partners only, with an active partner API key. Send this or `managedUserExternalId`, not both. (optional)
	managedUserExternalId := "managedUserExternalId_example" // string | List only the files uploaded for the managed user you registered with this `externalId` (your own identifier for the user), which are in the customer's own project; the list covers that project when this is sent. Partners only. Send this or `managedUserId`, not both. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadsAPI.ListUploads(context.Background()).Limit(limit).ProjectId(projectId).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.ListUploads``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListUploads`: ListUploads200Response
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.ListUploads`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiListUploadsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int32** | Maximum number of files to return | [default to 50]
 **projectId** | **string** | List only the files of this project. Without it the list covers every project the caller can open in the workspace. | 
 **managedUserId** | **string** | List only the files uploaded for this managed user (Widgetic&#39;s id for the user), which are in the customer&#39;s own project; the list covers that project when this is sent. Partners only, with an active partner API key. Send this or &#x60;managedUserExternalId&#x60;, not both. | 
 **managedUserExternalId** | **string** | List only the files uploaded for the managed user you registered with this &#x60;externalId&#x60; (your own identifier for the user), which are in the customer&#39;s own project; the list covers that project when this is sent. Partners only. Send this or &#x60;managedUserId&#x60;, not both. | 

### Return type

[**ListUploads200Response**](ListUploads200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveUploadManagedUser

> ManagedUserLabelResponse RemoveUploadManagedUser(ctx, id).Execute()

Take an upload's managed user label off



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
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The upload

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadsAPI.RemoveUploadManagedUser(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.RemoveUploadManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemoveUploadManagedUser`: ManagedUserLabelResponse
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.RemoveUploadManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The upload | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemoveUploadManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetUploadManagedUser

> ManagedUserLabelResponse SetUploadManagedUser(ctx, id).ManagedUserReference(managedUserReference).Execute()

Move an upload to another managed user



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
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The upload to move
	managedUserReference := *openapiclient.NewManagedUserReference() // ManagedUserReference | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadsAPI.SetUploadManagedUser(context.Background(), id).ManagedUserReference(managedUserReference).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.SetUploadManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetUploadManagedUser`: ManagedUserLabelResponse
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.SetUploadManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The upload to move | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetUploadManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **managedUserReference** | [**ManagedUserReference**](ManagedUserReference.md) |  | 

### Return type

[**ManagedUserLabelResponse**](ManagedUserLabelResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UploadFile

> UploadResponse UploadFile(ctx).File(file).ContextType(contextType).Source(source).ProjectId(projectId).WidgetId(widgetId).ConversationId(conversationId).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Purpose(purpose).Execute()

Upload a file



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
	file := os.NewFile(1234, "some_file") // *os.File | The file to store
	contextType := "contextType_example" // string | What the file is for. Send `content-property` for media that becomes widget content (images, video and PDF); the other values are used by Widgetic's own editor.  (optional) (default to "content-property")
	source := "source_example" // string | Which part of the product, or which client, the file comes from (optional) (default to "file-browser-upload")
	projectId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The project to file the file in. Not needed when `widgetId` or `conversationId` names the item the file is for, or when your key or connection covers one project only. (optional)
	widgetId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The widget the file is for. The file is filed in the widget's project. (optional)
	conversationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The conversation the file is for. The file is filed in the project of the conversation's widget. (optional)
	managedUserId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Upload the file for one of your managed users, by Widgetic's id for the user. Partners only, with an active partner API key. Send this or `managedUserExternalId`, not both. (optional)
	managedUserExternalId := "managedUserExternalId_example" // string | The same, by your own identifier for the user, the `externalId` you gave when you created the managed user. Partners only. Send this or `managedUserId`, not both. (optional)
	purpose := "purpose_example" // string | Where in your product you use the file. It is kept with the file, so that a customer's storage can be counted by purpose (`getManagedUserStorageUsage`). Optional; any other value is refused with 400 and `UPLOAD_INVALID_PURPOSE`. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UploadsAPI.UploadFile(context.Background()).File(file).ContextType(contextType).Source(source).ProjectId(projectId).WidgetId(widgetId).ConversationId(conversationId).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Purpose(purpose).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UploadsAPI.UploadFile``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UploadFile`: UploadResponse
	fmt.Fprintf(os.Stdout, "Response from `UploadsAPI.UploadFile`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiUploadFileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | ***os.File** | The file to store | 
 **contextType** | **string** | What the file is for. Send &#x60;content-property&#x60; for media that becomes widget content (images, video and PDF); the other values are used by Widgetic&#39;s own editor.  | [default to &quot;content-property&quot;]
 **source** | **string** | Which part of the product, or which client, the file comes from | [default to &quot;file-browser-upload&quot;]
 **projectId** | **string** | The project to file the file in. Not needed when &#x60;widgetId&#x60; or &#x60;conversationId&#x60; names the item the file is for, or when your key or connection covers one project only. | 
 **widgetId** | **string** | The widget the file is for. The file is filed in the widget&#39;s project. | 
 **conversationId** | **string** | The conversation the file is for. The file is filed in the project of the conversation&#39;s widget. | 
 **managedUserId** | **string** | Upload the file for one of your managed users, by Widgetic&#39;s id for the user. Partners only, with an active partner API key. Send this or &#x60;managedUserExternalId&#x60;, not both. | 
 **managedUserExternalId** | **string** | The same, by your own identifier for the user, the &#x60;externalId&#x60; you gave when you created the managed user. Partners only. Send this or &#x60;managedUserId&#x60;, not both. | 
 **purpose** | **string** | Where in your product you use the file. It is kept with the file, so that a customer&#39;s storage can be counted by purpose (&#x60;getManagedUserStorageUsage&#x60;). Optional; any other value is refused with 400 and &#x60;UPLOAD_INVALID_PURPOSE&#x60;. | 

### Return type

[**UploadResponse**](UploadResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

