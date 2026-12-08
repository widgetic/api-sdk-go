# \ABTestingAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CheckWorkspaceABTestAutoStop**](ABTestingAPI.md#CheckWorkspaceABTestAutoStop) | **Get** /workspaces/{workspaceId}/ab-tests/{testId}/auto-stop-check | Check Auto-Stop Status in Workspace
[**CreateWorkspaceABTest**](ABTestingAPI.md#CreateWorkspaceABTest) | **Post** /workspaces/{workspaceId}/ab-tests | Create AB Test in Workspace
[**DeleteWorkspaceABTest**](ABTestingAPI.md#DeleteWorkspaceABTest) | **Delete** /workspaces/{workspaceId}/ab-tests/{testId} | Delete AB Test from Workspace
[**GetAvailableMetrics**](ABTestingAPI.md#GetAvailableMetrics) | **Get** /metrics/available | Get Available Success Metrics
[**GetCompositionABGoalTargets**](ABTestingAPI.md#GetCompositionABGoalTargets) | **Get** /workspaces/{workspaceId}/compositions/{id}/ab-goal-targets | List the Elements of a Composition That Can Be an A/B Test Goal
[**GetWorkspaceABTest**](ABTestingAPI.md#GetWorkspaceABTest) | **Get** /workspaces/{workspaceId}/ab-tests/{testId} | Get AB Test from Workspace
[**GetWorkspaceABTestDiagnosis**](ABTestingAPI.md#GetWorkspaceABTestDiagnosis) | **Get** /workspaces/{workspaceId}/ab-tests/{testId}/diagnosis | Get AB Test AI Review from Workspace
[**GetWorkspaceABTestStatistics**](ABTestingAPI.md#GetWorkspaceABTestStatistics) | **Get** /workspaces/{workspaceId}/ab-tests/{testId}/statistics | Get AB Test Statistics from Workspace
[**ListWorkspaceABTests**](ABTestingAPI.md#ListWorkspaceABTests) | **Get** /workspaces/{workspaceId}/ab-tests | List AB Tests in Workspace
[**PauseWorkspaceABTest**](ABTestingAPI.md#PauseWorkspaceABTest) | **Post** /workspaces/{workspaceId}/ab-tests/{testId}/pause | Pause AB Test in Workspace
[**SetWorkspaceABTestDuration**](ABTestingAPI.md#SetWorkspaceABTestDuration) | **Put** /workspaces/{workspaceId}/ab-tests/{testId}/duration | Set AB Test Duration in Workspace
[**StartWorkspaceABTest**](ABTestingAPI.md#StartWorkspaceABTest) | **Post** /workspaces/{workspaceId}/ab-tests/{testId}/start | Start AB Test in Workspace
[**StopWorkspaceABTest**](ABTestingAPI.md#StopWorkspaceABTest) | **Post** /workspaces/{workspaceId}/ab-tests/{testId}/stop | Stop AB Test in Workspace
[**UpdateWorkspaceABTest**](ABTestingAPI.md#UpdateWorkspaceABTest) | **Put** /workspaces/{workspaceId}/ab-tests/{testId} | Update AB Test in Workspace
[**ValidateWorkspaceGoalTracking**](ABTestingAPI.md#ValidateWorkspaceGoalTracking) | **Post** /workspaces/{workspaceId}/ab-tests/validate-goal-tracking | Validate Goal Tracking in Workspace



## CheckWorkspaceABTestAutoStop

> CheckWorkspaceABTestAutoStopAnswerResponse CheckWorkspaceABTestAutoStop(ctx, workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Check Auto-Stop Status in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.CheckWorkspaceABTestAutoStop(context.Background(), workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.CheckWorkspaceABTestAutoStop``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CheckWorkspaceABTestAutoStop`: CheckWorkspaceABTestAutoStopAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.CheckWorkspaceABTestAutoStop`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiCheckWorkspaceABTestAutoStopRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**CheckWorkspaceABTestAutoStopAnswerResponse**](CheckWorkspaceABTestAutoStopAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateWorkspaceABTest

> ABTestAnswerResponse CreateWorkspaceABTest(ctx, workspaceId).IdempotencyKey(idempotencyKey).CreateABTestRequest(createABTestRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Create AB Test in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	createABTestRequest := *openapiclient.NewCreateABTestRequest("Homepage Hero Test", []openapiclient.CreateABTestRequestVariantsInner{*openapiclient.NewCreateABTestRequestVariantsInner("Variant A", "456e7890-e89b-12d3-a456-426614174003", float32(50))}, "clicks") // CreateABTestRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.CreateWorkspaceABTest(context.Background(), workspaceId).IdempotencyKey(idempotencyKey).CreateABTestRequest(createABTestRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.CreateWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateWorkspaceABTest`: ABTestAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.CreateWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **createABTestRequest** | [**CreateABTestRequest**](CreateABTestRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteWorkspaceABTest

> DeleteWorkspaceABTestResponse DeleteWorkspaceABTest(ctx, workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).ABTestRevisionRequest(aBTestRevisionRequest).Execute()

Delete AB Test from Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	aBTestRevisionRequest := *openapiclient.NewABTestRevisionRequest() // ABTestRevisionRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.DeleteWorkspaceABTest(context.Background(), workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).ABTestRevisionRequest(aBTestRevisionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.DeleteWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteWorkspaceABTest`: DeleteWorkspaceABTestResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.DeleteWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **aBTestRevisionRequest** | [**ABTestRevisionRequest**](ABTestRevisionRequest.md) |  | 

### Return type

[**DeleteWorkspaceABTestResponse**](DeleteWorkspaceABTestResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAvailableMetrics

> GetAvailableMetricsAnswerResponse GetAvailableMetrics(ctx).Execute()

Get Available Success Metrics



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
	resp, r, err := apiClient.ABTestingAPI.GetAvailableMetrics(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.GetAvailableMetrics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAvailableMetrics`: GetAvailableMetricsAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.GetAvailableMetrics`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetAvailableMetricsRequest struct via the builder pattern


### Return type

[**GetAvailableMetricsAnswerResponse**](GetAvailableMetricsAnswerResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCompositionABGoalTargets

> GetCompositionABGoalTargetsAnswerResponse GetCompositionABGoalTargets(ctx, workspaceId, id).Metric(metric).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

List the Elements of a Composition That Can Be an A/B Test Goal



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	id := "456e7890-e89b-12d3-a456-426614174003" // string | ID of the composition whose widget is read
	metric := "clicks" // string | Only the elements that can serve this goal (clicks, submissions or plays) (optional)
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.GetCompositionABGoalTargets(context.Background(), workspaceId, id).Metric(metric).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.GetCompositionABGoalTargets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCompositionABGoalTargets`: GetCompositionABGoalTargetsAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.GetCompositionABGoalTargets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**id** | **string** | ID of the composition whose widget is read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCompositionABGoalTargetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **metric** | **string** | Only the elements that can serve this goal (clicks, submissions or plays) | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**GetCompositionABGoalTargetsAnswerResponse**](GetCompositionABGoalTargetsAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceABTest

> ABTestAnswerResponse GetWorkspaceABTest(ctx, workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Get AB Test from Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.GetWorkspaceABTest(context.Background(), workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.GetWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceABTest`: ABTestAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.GetWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceABTestDiagnosis

> GetWorkspaceABTestDiagnosis200Response GetWorkspaceABTestDiagnosis(ctx, workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Get AB Test AI Review from Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.GetWorkspaceABTestDiagnosis(context.Background(), workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.GetWorkspaceABTestDiagnosis``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceABTestDiagnosis`: GetWorkspaceABTestDiagnosis200Response
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.GetWorkspaceABTestDiagnosis`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceABTestDiagnosisRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**GetWorkspaceABTestDiagnosis200Response**](GetWorkspaceABTestDiagnosis200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceABTestStatistics

> GetWorkspaceABTestStatistics200Response GetWorkspaceABTestStatistics(ctx, workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Get AB Test Statistics from Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.GetWorkspaceABTestStatistics(context.Background(), workspaceId, testId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.GetWorkspaceABTestStatistics``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceABTestStatistics`: GetWorkspaceABTestStatistics200Response
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.GetWorkspaceABTestStatistics`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceABTestStatisticsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**GetWorkspaceABTestStatistics200Response**](GetWorkspaceABTestStatistics200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceABTests

> ABTestListAnswerResponse ListWorkspaceABTests(ctx, workspaceId).Status(status).ProjectId(projectId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

List AB Tests in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	status := "running" // string | Filter tests by status (optional)
	projectId := "321e4567-e89b-12d3-a456-426614174009" // string | List only the tests of this project. Without it the list covers every project of the workspace the caller can open. (optional)
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.ListWorkspaceABTests(context.Background(), workspaceId).Status(status).ProjectId(projectId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.ListWorkspaceABTests``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceABTests`: ABTestListAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.ListWorkspaceABTests`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 

### Other Parameters

Other parameters are passed through a pointer to a apiListWorkspaceABTestsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **status** | **string** | Filter tests by status | 
 **projectId** | **string** | List only the tests of this project. Without it the list covers every project of the workspace the caller can open. | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ABTestListAnswerResponse**](ABTestListAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PauseWorkspaceABTest

> ABTestAnswerResponse PauseWorkspaceABTest(ctx, workspaceId, testId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).ABTestRevisionRequest(aBTestRevisionRequest).Execute()

Pause AB Test in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	aBTestRevisionRequest := *openapiclient.NewABTestRevisionRequest() // ABTestRevisionRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.PauseWorkspaceABTest(context.Background(), workspaceId, testId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).ABTestRevisionRequest(aBTestRevisionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.PauseWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PauseWorkspaceABTest`: ABTestAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.PauseWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiPauseWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **aBTestRevisionRequest** | [**ABTestRevisionRequest**](ABTestRevisionRequest.md) |  | 

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetWorkspaceABTestDuration

> SetWorkspaceABTestDurationAnswerResponse SetWorkspaceABTestDuration(ctx, workspaceId, testId).IdempotencyKey(idempotencyKey).SetWorkspaceABTestDurationRequest(setWorkspaceABTestDurationRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Set AB Test Duration in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	setWorkspaceABTestDurationRequest := *openapiclient.NewSetWorkspaceABTestDurationRequest(int32(30)) // SetWorkspaceABTestDurationRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.SetWorkspaceABTestDuration(context.Background(), workspaceId, testId).IdempotencyKey(idempotencyKey).SetWorkspaceABTestDurationRequest(setWorkspaceABTestDurationRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.SetWorkspaceABTestDuration``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetWorkspaceABTestDuration`: SetWorkspaceABTestDurationAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.SetWorkspaceABTestDuration`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetWorkspaceABTestDurationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **setWorkspaceABTestDurationRequest** | [**SetWorkspaceABTestDurationRequest**](SetWorkspaceABTestDurationRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**SetWorkspaceABTestDurationAnswerResponse**](SetWorkspaceABTestDurationAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StartWorkspaceABTest

> ABTestAnswerResponse StartWorkspaceABTest(ctx, workspaceId, testId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).ABTestRevisionRequest(aBTestRevisionRequest).Execute()

Start AB Test in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	aBTestRevisionRequest := *openapiclient.NewABTestRevisionRequest() // ABTestRevisionRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.StartWorkspaceABTest(context.Background(), workspaceId, testId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).ABTestRevisionRequest(aBTestRevisionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.StartWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StartWorkspaceABTest`: ABTestAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.StartWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiStartWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **aBTestRevisionRequest** | [**ABTestRevisionRequest**](ABTestRevisionRequest.md) |  | 

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## StopWorkspaceABTest

> StopWorkspaceABTestAnswerResponse StopWorkspaceABTest(ctx, workspaceId, testId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).StopWorkspaceABTestRequest(stopWorkspaceABTestRequest).Execute()

Stop AB Test in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	stopWorkspaceABTestRequest := *openapiclient.NewStopWorkspaceABTestRequest() // StopWorkspaceABTestRequest |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.StopWorkspaceABTest(context.Background(), workspaceId, testId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).StopWorkspaceABTestRequest(stopWorkspaceABTestRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.StopWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `StopWorkspaceABTest`: StopWorkspaceABTestAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.StopWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiStopWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **stopWorkspaceABTestRequest** | [**StopWorkspaceABTestRequest**](StopWorkspaceABTestRequest.md) |  | 

### Return type

[**StopWorkspaceABTestAnswerResponse**](StopWorkspaceABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateWorkspaceABTest

> ABTestAnswerResponse UpdateWorkspaceABTest(ctx, workspaceId, testId).IdempotencyKey(idempotencyKey).UpdateABTestRequest(updateABTestRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Update AB Test in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	testId := "123e4567-e89b-12d3-a456-426614174000" // string | AB test ID
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	updateABTestRequest := *openapiclient.NewUpdateABTestRequest() // UpdateABTestRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.UpdateWorkspaceABTest(context.Background(), workspaceId, testId).IdempotencyKey(idempotencyKey).UpdateABTestRequest(updateABTestRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.UpdateWorkspaceABTest``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateWorkspaceABTest`: ABTestAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.UpdateWorkspaceABTest`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 
**testId** | **string** | AB test ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateWorkspaceABTestRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **updateABTestRequest** | [**UpdateABTestRequest**](UpdateABTestRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ABTestAnswerResponse**](ABTestAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateWorkspaceGoalTracking

> ValidateWorkspaceGoalTrackingAnswerResponse ValidateWorkspaceGoalTracking(ctx, workspaceId).IdempotencyKey(idempotencyKey).ValidateWorkspaceGoalTrackingRequest(validateWorkspaceGoalTrackingRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Validate Goal Tracking in Workspace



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
	workspaceId := "789e0123-e89b-12d3-a456-426614174002" // string | The id of the workspace (its organization UUID)
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	validateWorkspaceGoalTrackingRequest := *openapiclient.NewValidateWorkspaceGoalTrackingRequest([]openapiclient.ValidateWorkspaceGoalTrackingRequestVariantsInner{*openapiclient.NewValidateWorkspaceGoalTrackingRequestVariantsInner("456e7890-e89b-12d3-a456-426614174003", "Control")}, []string{"SuccessMetrics_example"}) // ValidateWorkspaceGoalTrackingRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ABTestingAPI.ValidateWorkspaceGoalTracking(context.Background(), workspaceId).IdempotencyKey(idempotencyKey).ValidateWorkspaceGoalTrackingRequest(validateWorkspaceGoalTrackingRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ABTestingAPI.ValidateWorkspaceGoalTracking``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateWorkspaceGoalTracking`: ValidateWorkspaceGoalTrackingAnswerResponse
	fmt.Fprintf(os.Stdout, "Response from `ABTestingAPI.ValidateWorkspaceGoalTracking`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The id of the workspace (its organization UUID) | 

### Other Parameters

Other parameters are passed through a pointer to a apiValidateWorkspaceGoalTrackingRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **validateWorkspaceGoalTrackingRequest** | [**ValidateWorkspaceGoalTrackingRequest**](ValidateWorkspaceGoalTrackingRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ValidateWorkspaceGoalTrackingAnswerResponse**](ValidateWorkspaceGoalTrackingAnswerResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

