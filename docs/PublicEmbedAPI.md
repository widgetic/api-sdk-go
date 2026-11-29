# \PublicEmbedAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CallPublicCompositionAdapter**](PublicEmbedAPI.md#CallPublicCompositionAdapter) | **Post** /embed/compositions/{compositionId}/adapters/{adapterId}/{operation} | Call a gateway operation of an adapter a published widget uses
[**ClearPublicCompositionEntries**](PublicEmbedAPI.md#ClearPublicCompositionEntries) | **Delete** /embed/compositions/{compositionId}/entries/{table} | Reset one table of a composition
[**CreatePublicCompositionEntry**](PublicEmbedAPI.md#CreatePublicCompositionEntry) | **Post** /embed/compositions/{compositionId}/entries/{table} | Append a visitor entry through the gateway
[**GetPublicCompositionEmbed**](PublicEmbedAPI.md#GetPublicCompositionEmbed) | **Get** /embed/compositions/{compositionId} | Resolve a composition UUID to a published widget URL
[**GetPublicCompositionIframe**](PublicEmbedAPI.md#GetPublicCompositionIframe) | **Get** /embed/compositions/{compositionId}/frame | Embed a published composition with its saved values
[**GetPublicWorkflow**](PublicEmbedAPI.md#GetPublicWorkflow) | **Get** /embed/workflows/{workflowId} | Read the published Workflow of an embed
[**GetPublicWorkflowFrame**](PublicEmbedAPI.md#GetPublicWorkflowFrame) | **Get** /embed/workflows/{workflowId}/frame | Show a published Workflow in a page of its own
[**GetPublicWorkflowVersion**](PublicEmbedAPI.md#GetPublicWorkflowVersion) | **Get** /embed/workflows/{workflowId}/versions/{versionId} | Read one published version of a Workflow
[**PostPublicCompositionEmbedStatus**](PublicEmbedAPI.md#PostPublicCompositionEmbedStatus) | **Post** /embed/compositions/status | Batch-check whether compositions are currently served for embed
[**ReportPublicWorkflowEvents**](PublicEmbedAPI.md#ReportPublicWorkflowEvents) | **Post** /embed/workflows/{workflowId}/events | Report what visitors did in a Workflow, as counts
[**UploadPublicCompositionAdapterFile**](PublicEmbedAPI.md#UploadPublicCompositionAdapterFile) | **Put** /embed/compositions/{compositionId}/adapters/upload/files/{ticket} | Send the file a visitor chose through the upload adapter of a published widget



## CallPublicCompositionAdapter

> PublicAdapterCallResult CallPublicCompositionAdapter(ctx, compositionId, adapterId, operation).PublicAdapterCallRequest(publicAdapterCallRequest).Execute()

Call a gateway operation of an adapter a published widget uses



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
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	adapterId := "adapterId_example" // string | The id of the adapter, the name its module is known by, for example `upload`.
	operation := "operation_example" // string | The name of one operation of the adapter, as its documentation gives it.
	publicAdapterCallRequest := *openapiclient.NewPublicAdapterCallRequest("RequestId_example") // PublicAdapterCallRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.CallPublicCompositionAdapter(context.Background(), compositionId, adapterId, operation).PublicAdapterCallRequest(publicAdapterCallRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.CallPublicCompositionAdapter``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CallPublicCompositionAdapter`: PublicAdapterCallResult
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.CallPublicCompositionAdapter`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**compositionId** | **string** |  | 
**adapterId** | **string** | The id of the adapter, the name its module is known by, for example &#x60;upload&#x60;. | 
**operation** | **string** | The name of one operation of the adapter, as its documentation gives it. | 

### Other Parameters

Other parameters are passed through a pointer to a apiCallPublicCompositionAdapterRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **publicAdapterCallRequest** | [**PublicAdapterCallRequest**](PublicAdapterCallRequest.md) |  | 

### Return type

[**PublicAdapterCallResult**](PublicAdapterCallResult.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ClearPublicCompositionEntries

> SuccessResponse ClearPublicCompositionEntries(ctx, compositionId, table).XWidgeticWriteToken(xWidgeticWriteToken).Execute()

Reset one table of a composition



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
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	table := "table_example" // string | 
	xWidgeticWriteToken := "xWidgeticWriteToken_example" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.ClearPublicCompositionEntries(context.Background(), compositionId, table).XWidgeticWriteToken(xWidgeticWriteToken).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.ClearPublicCompositionEntries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ClearPublicCompositionEntries`: SuccessResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.ClearPublicCompositionEntries`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**compositionId** | **string** |  | 
**table** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiClearPublicCompositionEntriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xWidgeticWriteToken** | **string** |  | 

### Return type

[**SuccessResponse**](SuccessResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreatePublicCompositionEntry

> PublicCompositionEntryCreated CreatePublicCompositionEntry(ctx, compositionId, table).PublicCompositionEntryRequest(publicCompositionEntryRequest).XWidgeticWriteToken(xWidgeticWriteToken).XWidgeticVisitorId(xWidgeticVisitorId).Execute()

Append a visitor entry through the gateway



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
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	table := "table_example" // string | 
	publicCompositionEntryRequest := *openapiclient.NewPublicCompositionEntryRequest(map[string]interface{}{"key": interface{}(123)}) // PublicCompositionEntryRequest | 
	xWidgeticWriteToken := "xWidgeticWriteToken_example" // string | Signed per-composition write token handed to the widget in `widgetic:host` as `entries.writeToken` (and returned by `GET /embed/compositions/{compositionId}` as `entryWriteToken`). Required when the request comes from the shared Widgetic artifact origin; verified whenever present. (optional)
	xWidgeticVisitorId := "xWidgeticVisitorId_example" // string | A random id the widget's browser makes once and keeps (16 to 64 characters of `A-Za-z0-9_-`), sent so a table's per-visitor `limit` (declared in the widget database file) can count this browser. Not an identity and not a secret. Without it, or with a malformed value, the limit counts only by network address. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.CreatePublicCompositionEntry(context.Background(), compositionId, table).PublicCompositionEntryRequest(publicCompositionEntryRequest).XWidgeticWriteToken(xWidgeticWriteToken).XWidgeticVisitorId(xWidgeticVisitorId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.CreatePublicCompositionEntry``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePublicCompositionEntry`: PublicCompositionEntryCreated
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.CreatePublicCompositionEntry`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**compositionId** | **string** |  | 
**table** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePublicCompositionEntryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **publicCompositionEntryRequest** | [**PublicCompositionEntryRequest**](PublicCompositionEntryRequest.md) |  | 
 **xWidgeticWriteToken** | **string** | Signed per-composition write token handed to the widget in &#x60;widgetic:host&#x60; as &#x60;entries.writeToken&#x60; (and returned by &#x60;GET /embed/compositions/{compositionId}&#x60; as &#x60;entryWriteToken&#x60;). Required when the request comes from the shared Widgetic artifact origin; verified whenever present. | 
 **xWidgeticVisitorId** | **string** | A random id the widget&#39;s browser makes once and keeps (16 to 64 characters of &#x60;A-Za-z0-9_-&#x60;), sent so a table&#39;s per-visitor &#x60;limit&#x60; (declared in the widget database file) can count this browser. Not an identity and not a secret. Without it, or with a malformed value, the limit counts only by network address. | 

### Return type

[**PublicCompositionEntryCreated**](PublicCompositionEntryCreated.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicCompositionEmbed

> GetPublicCompositionEmbed200Response GetPublicCompositionEmbed(ctx, compositionId).Execute()

Resolve a composition UUID to a published widget URL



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
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.GetPublicCompositionEmbed(context.Background(), compositionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.GetPublicCompositionEmbed``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicCompositionEmbed`: GetPublicCompositionEmbed200Response
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.GetPublicCompositionEmbed`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**compositionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicCompositionEmbedRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetPublicCompositionEmbed200Response**](GetPublicCompositionEmbed200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicCompositionIframe

> string GetPublicCompositionIframe(ctx, compositionId).Execute()

Embed a published composition with its saved values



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
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.GetPublicCompositionIframe(context.Background(), compositionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.GetPublicCompositionIframe``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicCompositionIframe`: string
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.GetPublicCompositionIframe`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**compositionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicCompositionIframeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/html, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicWorkflow

> PublicWorkflowResponse GetPublicWorkflow(ctx, workflowId).Execute()

Read the published Workflow of an embed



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
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.GetPublicWorkflow(context.Background(), workflowId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.GetPublicWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicWorkflow`: PublicWorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.GetPublicWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workflowId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PublicWorkflowResponse**](PublicWorkflowResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicWorkflowFrame

> string GetPublicWorkflowFrame(ctx, workflowId).Execute()

Show a published Workflow in a page of its own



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
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.GetPublicWorkflowFrame(context.Background(), workflowId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.GetPublicWorkflowFrame``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicWorkflowFrame`: string
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.GetPublicWorkflowFrame`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workflowId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicWorkflowFrameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/html, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPublicWorkflowVersion

> PublicWorkflowResponse GetPublicWorkflowVersion(ctx, workflowId, versionId).Execute()

Read one published version of a Workflow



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
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	versionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.GetPublicWorkflowVersion(context.Background(), workflowId, versionId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.GetPublicWorkflowVersion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPublicWorkflowVersion`: PublicWorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.GetPublicWorkflowVersion`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workflowId** | **string** |  | 
**versionId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPublicWorkflowVersionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**PublicWorkflowResponse**](PublicWorkflowResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostPublicCompositionEmbedStatus

> PostPublicCompositionEmbedStatus200Response PostPublicCompositionEmbedStatus(ctx).PostPublicCompositionEmbedStatusRequest(postPublicCompositionEmbedStatusRequest).Execute()

Batch-check whether compositions are currently served for embed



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
	postPublicCompositionEmbedStatusRequest := *openapiclient.NewPostPublicCompositionEmbedStatusRequest([]string{"Ids_example"}) // PostPublicCompositionEmbedStatusRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.PostPublicCompositionEmbedStatus(context.Background()).PostPublicCompositionEmbedStatusRequest(postPublicCompositionEmbedStatusRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.PostPublicCompositionEmbedStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostPublicCompositionEmbedStatus`: PostPublicCompositionEmbedStatus200Response
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.PostPublicCompositionEmbedStatus`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostPublicCompositionEmbedStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **postPublicCompositionEmbedStatusRequest** | [**PostPublicCompositionEmbedStatusRequest**](PostPublicCompositionEmbedStatusRequest.md) |  | 

### Return type

[**PostPublicCompositionEmbedStatus200Response**](PostPublicCompositionEmbedStatus200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReportPublicWorkflowEvents

> ReportPublicWorkflowEvents200Response ReportPublicWorkflowEvents(ctx, workflowId).PublicWorkflowEventsRequest(publicWorkflowEventsRequest).Execute()

Report what visitors did in a Workflow, as counts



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
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	publicWorkflowEventsRequest := *openapiclient.NewPublicWorkflowEventsRequest("VersionId_example", "Token_example") // PublicWorkflowEventsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.ReportPublicWorkflowEvents(context.Background(), workflowId).PublicWorkflowEventsRequest(publicWorkflowEventsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.ReportPublicWorkflowEvents``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReportPublicWorkflowEvents`: ReportPublicWorkflowEvents200Response
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.ReportPublicWorkflowEvents`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workflowId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiReportPublicWorkflowEventsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **publicWorkflowEventsRequest** | [**PublicWorkflowEventsRequest**](PublicWorkflowEventsRequest.md) |  | 

### Return type

[**ReportPublicWorkflowEvents200Response**](ReportPublicWorkflowEvents200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json, text/plain
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UploadPublicCompositionAdapterFile

> PublicAdapterFileResult UploadPublicCompositionAdapterFile(ctx, compositionId, ticket).Body(body).Execute()

Send the file a visitor chose through the upload adapter of a published widget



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
	compositionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	ticket := "ticket_example" // string | The ticket the `begin-upload` operation answered with.
	body := os.NewFile(1234, "some_file") // *os.File | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PublicEmbedAPI.UploadPublicCompositionAdapterFile(context.Background(), compositionId, ticket).Body(body).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PublicEmbedAPI.UploadPublicCompositionAdapterFile``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UploadPublicCompositionAdapterFile`: PublicAdapterFileResult
	fmt.Fprintf(os.Stdout, "Response from `PublicEmbedAPI.UploadPublicCompositionAdapterFile`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**compositionId** | **string** |  | 
**ticket** | **string** | The ticket the &#x60;begin-upload&#x60; operation answered with. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUploadPublicCompositionAdapterFileRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | ***os.File** |  | 

### Return type

[**PublicAdapterFileResult**](PublicAdapterFileResult.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/pdf, audio/aac, audio/flac, audio/mp4, audio/mpeg, audio/ogg, audio/wav, audio/webm, image/gif, image/heic, image/heif, image/jpeg, image/png, image/webp, video/mp4, video/quicktime, video/webm
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

