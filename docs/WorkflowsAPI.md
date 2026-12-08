# \WorkflowsAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ArchiveWorkspaceWorkflow**](WorkflowsAPI.md#ArchiveWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/archive | Archive a Workflow
[**CreateWorkspaceWorkflow**](WorkflowsAPI.md#CreateWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows | Create a Workflow
[**CreateWorkspaceWorkflowFromPreset**](WorkflowsAPI.md#CreateWorkspaceWorkflowFromPreset) | **Post** /workspaces/{workspaceId}/workflows/from-preset | Start a Workflow from a starting point
[**DeleteWorkspaceWorkflow**](WorkflowsAPI.md#DeleteWorkspaceWorkflow) | **Delete** /workspaces/{workspaceId}/workflows/{workflowId} | Delete a Workflow
[**DiscardWorkspaceWorkflowChanges**](WorkflowsAPI.md#DiscardWorkspaceWorkflowChanges) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/discard | Discard the Unpublished Changes of a Workflow
[**DuplicateWorkspaceWorkflow**](WorkflowsAPI.md#DuplicateWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/duplicate | Duplicate a Workflow
[**GetWorkspaceWorkflow**](WorkflowsAPI.md#GetWorkspaceWorkflow) | **Get** /workspaces/{workspaceId}/workflows/{workflowId} | Get a Workflow
[**GetWorkspaceWorkflowStats**](WorkflowsAPI.md#GetWorkspaceWorkflowStats) | **Get** /workspaces/{workspaceId}/workflows/{workflowId}/stats | Get what Visitors Did in a Workflow
[**GetWorkspaceWorkflowVersion**](WorkflowsAPI.md#GetWorkspaceWorkflowVersion) | **Get** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId} | Get a Published Version of a Workflow
[**ListWorkspaceWorkflowCompositionOptions**](WorkflowsAPI.md#ListWorkspaceWorkflowCompositionOptions) | **Get** /workspaces/{workspaceId}/workflows/composition-options | List the compositions a workflow can show, and what each can do
[**ListWorkspaceWorkflowPresets**](WorkflowsAPI.md#ListWorkspaceWorkflowPresets) | **Get** /workspaces/{workspaceId}/workflows/presets | List the starting points for a new Workflow
[**ListWorkspaceWorkflowVersions**](WorkflowsAPI.md#ListWorkspaceWorkflowVersions) | **Get** /workspaces/{workspaceId}/workflows/{workflowId}/versions | List the Published Versions of a Workflow
[**ListWorkspaceWorkflows**](WorkflowsAPI.md#ListWorkspaceWorkflows) | **Get** /workspaces/{workspaceId}/workflows | List the Workflows of a Workspace
[**PauseWorkspaceWorkflow**](WorkflowsAPI.md#PauseWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/pause | Pause a Workflow
[**PublishWorkspaceWorkflow**](WorkflowsAPI.md#PublishWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/publish | Publish the Draft of a Workflow
[**RemoveWorkspaceWorkflowManagedUser**](WorkflowsAPI.md#RemoveWorkspaceWorkflowManagedUser) | **Delete** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Take a Workflow&#39;s Managed User Label Off
[**RestoreWorkspaceWorkflowVersion**](WorkflowsAPI.md#RestoreWorkspaceWorkflowVersion) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/versions/{versionId}/restore | Restore a Version of a Workflow into the Draft
[**ResumeWorkspaceWorkflow**](WorkflowsAPI.md#ResumeWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/resume | Resume a Paused Workflow
[**SaveWorkspaceWorkflow**](WorkflowsAPI.md#SaveWorkspaceWorkflow) | **Put** /workspaces/{workspaceId}/workflows/{workflowId} | Save the Draft of a Workflow
[**SetWorkspaceWorkflowManagedUser**](WorkflowsAPI.md#SetWorkspaceWorkflowManagedUser) | **Put** /workspaces/{workspaceId}/workflows/{workflowId}/managed-user | Move a Workflow to Another Managed User
[**UnarchiveWorkspaceWorkflow**](WorkflowsAPI.md#UnarchiveWorkspaceWorkflow) | **Post** /workspaces/{workspaceId}/workflows/{workflowId}/unarchive | Unarchive a Workflow



## ArchiveWorkspaceWorkflow

> WorkflowResponse ArchiveWorkspaceWorkflow(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Archive a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.ArchiveWorkspaceWorkflow(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.ArchiveWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ArchiveWorkspaceWorkflow`: WorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.ArchiveWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiArchiveWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateWorkspaceWorkflow

> WorkflowDetailResponse CreateWorkspaceWorkflow(ctx, workspaceId).IdempotencyKey(idempotencyKey).CreateWorkspaceWorkflowRequest(createWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Create a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	createWorkspaceWorkflowRequest := *openapiclient.NewCreateWorkspaceWorkflowRequest("Welcome journey") // CreateWorkspaceWorkflowRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.CreateWorkspaceWorkflow(context.Background(), workspaceId).IdempotencyKey(idempotencyKey).CreateWorkspaceWorkflowRequest(createWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.CreateWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateWorkspaceWorkflow`: WorkflowDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.CreateWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **createWorkspaceWorkflowRequest** | [**CreateWorkspaceWorkflowRequest**](CreateWorkspaceWorkflowRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## CreateWorkspaceWorkflowFromPreset

> WorkflowDetailResponse CreateWorkspaceWorkflowFromPreset(ctx, workspaceId).IdempotencyKey(idempotencyKey).CreateWorkspaceWorkflowFromPresetRequest(createWorkspaceWorkflowFromPresetRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Start a Workflow from a starting point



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	createWorkspaceWorkflowFromPresetRequest := *openapiclient.NewCreateWorkspaceWorkflowFromPresetRequest("welcome-then-offer") // CreateWorkspaceWorkflowFromPresetRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.CreateWorkspaceWorkflowFromPreset(context.Background(), workspaceId).IdempotencyKey(idempotencyKey).CreateWorkspaceWorkflowFromPresetRequest(createWorkspaceWorkflowFromPresetRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.CreateWorkspaceWorkflowFromPreset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateWorkspaceWorkflowFromPreset`: WorkflowDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.CreateWorkspaceWorkflowFromPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreateWorkspaceWorkflowFromPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **createWorkspaceWorkflowFromPresetRequest** | [**CreateWorkspaceWorkflowFromPresetRequest**](CreateWorkspaceWorkflowFromPresetRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteWorkspaceWorkflow

> DeleteWorkspaceWorkflow200Response DeleteWorkspaceWorkflow(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Delete a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.DeleteWorkspaceWorkflow(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.DeleteWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteWorkspaceWorkflow`: DeleteWorkspaceWorkflow200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.DeleteWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**DeleteWorkspaceWorkflow200Response**](DeleteWorkspaceWorkflow200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DiscardWorkspaceWorkflowChanges

> WorkflowDetailResponse DiscardWorkspaceWorkflowChanges(ctx, workspaceId, workflowId).PublishWorkspaceWorkflowRequest(publishWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Discard the Unpublished Changes of a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	publishWorkspaceWorkflowRequest := *openapiclient.NewPublishWorkspaceWorkflowRequest(int32(123)) // PublishWorkspaceWorkflowRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.DiscardWorkspaceWorkflowChanges(context.Background(), workspaceId, workflowId).PublishWorkspaceWorkflowRequest(publishWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.DiscardWorkspaceWorkflowChanges``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DiscardWorkspaceWorkflowChanges`: WorkflowDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.DiscardWorkspaceWorkflowChanges`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiDiscardWorkspaceWorkflowChangesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **publishWorkspaceWorkflowRequest** | [**PublishWorkspaceWorkflowRequest**](PublishWorkspaceWorkflowRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DuplicateWorkspaceWorkflow

> WorkflowDetailResponse DuplicateWorkspaceWorkflow(ctx, workspaceId, workflowId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Duplicate a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.DuplicateWorkspaceWorkflow(context.Background(), workspaceId, workflowId).IdempotencyKey(idempotencyKey).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.DuplicateWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DuplicateWorkspaceWorkflow`: WorkflowDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.DuplicateWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiDuplicateWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceWorkflow

> WorkflowDetailResponse GetWorkspaceWorkflow(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Get a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.GetWorkspaceWorkflow(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.GetWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceWorkflow`: WorkflowDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.GetWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceWorkflowStats

> GetWorkspaceWorkflowStats200Response GetWorkspaceWorkflowStats(ctx, workspaceId, workflowId).VersionId(versionId).From(from).To(to).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Get what Visitors Did in a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	versionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Count one version only (optional)
	from := "2026-10-01" // string | First UTC day (YYYY-MM-DD) (optional)
	to := "2026-10-27" // string | Last UTC day (YYYY-MM-DD) (optional)
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.GetWorkspaceWorkflowStats(context.Background(), workspaceId, workflowId).VersionId(versionId).From(from).To(to).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.GetWorkspaceWorkflowStats``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceWorkflowStats`: GetWorkspaceWorkflowStats200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.GetWorkspaceWorkflowStats`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceWorkflowStatsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **versionId** | **string** | Count one version only | 
 **from** | **string** | First UTC day (YYYY-MM-DD) | 
 **to** | **string** | Last UTC day (YYYY-MM-DD) | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**GetWorkspaceWorkflowStats200Response**](GetWorkspaceWorkflowStats200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetWorkspaceWorkflowVersion

> GetWorkspaceWorkflowVersion200Response GetWorkspaceWorkflowVersion(ctx, workspaceId, workflowId, versionId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Get a Published Version of a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	versionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The id of a published version of the workflow
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.GetWorkspaceWorkflowVersion(context.Background(), workspaceId, workflowId, versionId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.GetWorkspaceWorkflowVersion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetWorkspaceWorkflowVersion`: GetWorkspaceWorkflowVersion200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.GetWorkspaceWorkflowVersion`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 
**versionId** | **string** | The id of a published version of the workflow | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetWorkspaceWorkflowVersionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**GetWorkspaceWorkflowVersion200Response**](GetWorkspaceWorkflowVersion200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceWorkflowCompositionOptions

> ListWorkspaceWorkflowCompositionOptions200Response ListWorkspaceWorkflowCompositionOptions(ctx, workspaceId).Search(search).ProjectId(projectId).Ids(ids).Limit(limit).Offset(offset).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

List the compositions a workflow can show, and what each can do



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	search := "search_example" // string | Text the composition's name must contain (optional)
	projectId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only the compositions of this project (a UUID). Without it, those of every project you may open. (optional)
	ids := "ids_example" // string | Only these compositions (comma-separated ids, at most 50), those of them you may see. Ask for the compositions a workflow shows with this, so each is found whatever page it would be on. An id you may not see is left out, as one that does not exist is.  (optional)
	limit := int32(56) // int32 | Page size (1-100, 50 when not given) (optional)
	offset := int32(56) // int32 | How many to skip (0 when not given) (optional)
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.ListWorkspaceWorkflowCompositionOptions(context.Background(), workspaceId).Search(search).ProjectId(projectId).Ids(ids).Limit(limit).Offset(offset).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.ListWorkspaceWorkflowCompositionOptions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceWorkflowCompositionOptions`: ListWorkspaceWorkflowCompositionOptions200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.ListWorkspaceWorkflowCompositionOptions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListWorkspaceWorkflowCompositionOptionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Text the composition&#39;s name must contain | 
 **projectId** | **string** | Only the compositions of this project (a UUID). Without it, those of every project you may open. | 
 **ids** | **string** | Only these compositions (comma-separated ids, at most 50), those of them you may see. Ask for the compositions a workflow shows with this, so each is found whatever page it would be on. An id you may not see is left out, as one that does not exist is.  | 
 **limit** | **int32** | Page size (1-100, 50 when not given) | 
 **offset** | **int32** | How many to skip (0 when not given) | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ListWorkspaceWorkflowCompositionOptions200Response**](ListWorkspaceWorkflowCompositionOptions200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceWorkflowPresets

> ListWorkspaceWorkflowPresets200Response ListWorkspaceWorkflowPresets(ctx, workspaceId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

List the starting points for a new Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.ListWorkspaceWorkflowPresets(context.Background(), workspaceId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.ListWorkspaceWorkflowPresets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceWorkflowPresets`: ListWorkspaceWorkflowPresets200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.ListWorkspaceWorkflowPresets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListWorkspaceWorkflowPresetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ListWorkspaceWorkflowPresets200Response**](ListWorkspaceWorkflowPresets200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceWorkflowVersions

> ListWorkspaceWorkflowVersions200Response ListWorkspaceWorkflowVersions(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

List the Published Versions of a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.ListWorkspaceWorkflowVersions(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.ListWorkspaceWorkflowVersions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceWorkflowVersions`: ListWorkspaceWorkflowVersions200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.ListWorkspaceWorkflowVersions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiListWorkspaceWorkflowVersionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ListWorkspaceWorkflowVersions200Response**](ListWorkspaceWorkflowVersions200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListWorkspaceWorkflows

> ListWorkspaceWorkflows200Response ListWorkspaceWorkflows(ctx, workspaceId).Search(search).ProjectId(projectId).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Status(status).Sort(sort).Limit(limit).Offset(offset).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

List the Workflows of a Workspace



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	search := "search_example" // string | Text the workflow's name must contain (optional)
	projectId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only the workflows of this project (a UUID). Without it, the workflows of every project you may open. (optional)
	managedUserId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Only the workflows made for this customer of yours (a managed user, by Widgetic's id). Partners only, with an active partner API key. They are in the customer's own project, and the list covers that project when this is sent. Not together with `managedUserExternalId`. (optional)
	managedUserExternalId := "managedUserExternalId_example" // string | Only the workflows made for the customer you registered with this id of your own (a managed user's `externalId`). Partners only. They are in the customer's own project, and the list covers that project when this is sent. Not together with `managedUserId`. (optional)
	status := "status_example" // string | One state to list (`draft`, `live`, `paused`, `archived`), or `all` for every state. Without it, the ones in use (draft, live and paused). (optional)
	sort := "runsCount:desc" // string | `<field>:<asc|desc>` where field is createdAt, lastPublishedAt, runsCount or name (or just asc / desc for createdAt). Newest first when not given. (optional)
	limit := int32(56) // int32 | Page size (1-100, 50 when not given) (optional)
	offset := int32(56) // int32 | How many to skip (0 when not given) (optional)
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.ListWorkspaceWorkflows(context.Background(), workspaceId).Search(search).ProjectId(projectId).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Status(status).Sort(sort).Limit(limit).Offset(offset).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.ListWorkspaceWorkflows``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListWorkspaceWorkflows`: ListWorkspaceWorkflows200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.ListWorkspaceWorkflows`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 

### Other Parameters

Other parameters are passed through a pointer to a apiListWorkspaceWorkflowsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **search** | **string** | Text the workflow&#39;s name must contain | 
 **projectId** | **string** | Only the workflows of this project (a UUID). Without it, the workflows of every project you may open. | 
 **managedUserId** | **string** | Only the workflows made for this customer of yours (a managed user, by Widgetic&#39;s id). Partners only, with an active partner API key. They are in the customer&#39;s own project, and the list covers that project when this is sent. Not together with &#x60;managedUserExternalId&#x60;. | 
 **managedUserExternalId** | **string** | Only the workflows made for the customer you registered with this id of your own (a managed user&#39;s &#x60;externalId&#x60;). Partners only. They are in the customer&#39;s own project, and the list covers that project when this is sent. Not together with &#x60;managedUserId&#x60;. | 
 **status** | **string** | One state to list (&#x60;draft&#x60;, &#x60;live&#x60;, &#x60;paused&#x60;, &#x60;archived&#x60;), or &#x60;all&#x60; for every state. Without it, the ones in use (draft, live and paused). | 
 **sort** | **string** | &#x60;&lt;field&gt;:&lt;asc|desc&gt;&#x60; where field is createdAt, lastPublishedAt, runsCount or name (or just asc / desc for createdAt). Newest first when not given. | 
 **limit** | **int32** | Page size (1-100, 50 when not given) | 
 **offset** | **int32** | How many to skip (0 when not given) | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**ListWorkspaceWorkflows200Response**](ListWorkspaceWorkflows200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PauseWorkspaceWorkflow

> WorkflowResponse PauseWorkspaceWorkflow(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Pause a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.PauseWorkspaceWorkflow(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.PauseWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PauseWorkspaceWorkflow`: WorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.PauseWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiPauseWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PublishWorkspaceWorkflow

> PublishWorkspaceWorkflow200Response PublishWorkspaceWorkflow(ctx, workspaceId, workflowId).IdempotencyKey(idempotencyKey).PublishWorkspaceWorkflowRequest(publishWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Publish the Draft of a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	publishWorkspaceWorkflowRequest := *openapiclient.NewPublishWorkspaceWorkflowRequest(int32(123)) // PublishWorkspaceWorkflowRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.PublishWorkspaceWorkflow(context.Background(), workspaceId, workflowId).IdempotencyKey(idempotencyKey).PublishWorkspaceWorkflowRequest(publishWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.PublishWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PublishWorkspaceWorkflow`: PublishWorkspaceWorkflow200Response
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.PublishWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiPublishWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **publishWorkspaceWorkflowRequest** | [**PublishWorkspaceWorkflowRequest**](PublishWorkspaceWorkflowRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**PublishWorkspaceWorkflow200Response**](PublishWorkspaceWorkflow200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveWorkspaceWorkflowManagedUser

> ManagedUserLabelResponse RemoveWorkspaceWorkflowManagedUser(ctx, workspaceId, workflowId).Execute()

Take a Workflow's Managed User Label Off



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.RemoveWorkspaceWorkflowManagedUser(context.Background(), workspaceId, workflowId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.RemoveWorkspaceWorkflowManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemoveWorkspaceWorkflowManagedUser`: ManagedUserLabelResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.RemoveWorkspaceWorkflowManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemoveWorkspaceWorkflowManagedUserRequest struct via the builder pattern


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


## RestoreWorkspaceWorkflowVersion

> WorkflowDetailResponse RestoreWorkspaceWorkflowVersion(ctx, workspaceId, workflowId, versionId).PublishWorkspaceWorkflowRequest(publishWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Restore a Version of a Workflow into the Draft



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	versionId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The id of a published version of the workflow
	publishWorkspaceWorkflowRequest := *openapiclient.NewPublishWorkspaceWorkflowRequest(int32(123)) // PublishWorkspaceWorkflowRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.RestoreWorkspaceWorkflowVersion(context.Background(), workspaceId, workflowId, versionId).PublishWorkspaceWorkflowRequest(publishWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.RestoreWorkspaceWorkflowVersion``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RestoreWorkspaceWorkflowVersion`: WorkflowDetailResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.RestoreWorkspaceWorkflowVersion`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 
**versionId** | **string** | The id of a published version of the workflow | 

### Other Parameters

Other parameters are passed through a pointer to a apiRestoreWorkspaceWorkflowVersionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **publishWorkspaceWorkflowRequest** | [**PublishWorkspaceWorkflowRequest**](PublishWorkspaceWorkflowRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowDetailResponse**](WorkflowDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResumeWorkspaceWorkflow

> WorkflowResponse ResumeWorkspaceWorkflow(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Resume a Paused Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.ResumeWorkspaceWorkflow(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.ResumeWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResumeWorkspaceWorkflow`: WorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.ResumeWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiResumeWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SaveWorkspaceWorkflow

> WorkflowResponse SaveWorkspaceWorkflow(ctx, workspaceId, workflowId).SaveWorkspaceWorkflowRequest(saveWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Save the Draft of a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	saveWorkspaceWorkflowRequest := *openapiclient.NewSaveWorkspaceWorkflowRequest(int32(123)) // SaveWorkspaceWorkflowRequest | 
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.SaveWorkspaceWorkflow(context.Background(), workspaceId, workflowId).SaveWorkspaceWorkflowRequest(saveWorkspaceWorkflowRequest).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.SaveWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SaveWorkspaceWorkflow`: WorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.SaveWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiSaveWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **saveWorkspaceWorkflowRequest** | [**SaveWorkspaceWorkflowRequest**](SaveWorkspaceWorkflowRequest.md) |  | 
 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetWorkspaceWorkflowManagedUser

> ManagedUserLabelResponse SetWorkspaceWorkflowManagedUser(ctx, workspaceId, workflowId).ManagedUserReference(managedUserReference).Execute()

Move a Workflow to Another Managed User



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	managedUserReference := *openapiclient.NewManagedUserReference() // ManagedUserReference | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.SetWorkspaceWorkflowManagedUser(context.Background(), workspaceId, workflowId).ManagedUserReference(managedUserReference).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.SetWorkspaceWorkflowManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetWorkspaceWorkflowManagedUser`: ManagedUserLabelResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.SetWorkspaceWorkflowManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetWorkspaceWorkflowManagedUserRequest struct via the builder pattern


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


## UnarchiveWorkspaceWorkflow

> WorkflowResponse UnarchiveWorkspaceWorkflow(ctx, workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()

Unarchive a Workflow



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
	workspaceId := "7d0b4c1a-2f6e-4f3a-9b1c-5e8a3d2c1b0f" // string | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (`X-Managed-User-Id`, or an editor session) always names your partner workspace, the one an editor session answers with (`workspaceId`): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (`RESOURCE_WORKSPACE_NOT_FOUND`). 
	workflowId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The workflow's id
	xManagedUserId := "3f2b8c1e-7a4d-4e0b-9c55-2d1a6b7e8f90" // string | The id Widgetic gave the managed user (`POST /managed-users`). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)
	xManagedUserExternalId := "customer-1042" // string | Your own id for the managed user (its `externalId`), when you do not keep Widgetic's. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer's work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user's compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers `404` (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers `404` with `MANAGED_USER_NOT_FOUND`. What the call makes is filed in the managed user's own project (the hidden project made with the user, `projectId` of the managed user), and the call reaches no other project; a user that has none yet answers `404` with `MANAGED_USER_PROJECT_NOT_FOUND`, and a key limited to some projects cannot send this header (`403`, `MANAGED_USER_SCOPE_NOT_ALLOWED`). An empty, repeated or malformed header is `400` with `MANAGED_USER_SCOPE_INVALID`; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with `403` and `MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE`: send it without the header. Only a partner's API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with `403` and `MANAGED_USER_SCOPE_NOT_ALLOWED`, and an API key that is not a partner's finds no managed user (`404` with `MANAGED_USER_NOT_FOUND`). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer's browser holds, use an editor session. An `Idempotency-Key` is kept apart for each managed user. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.WorkflowsAPI.UnarchiveWorkspaceWorkflow(context.Background(), workspaceId, workflowId).XManagedUserId(xManagedUserId).XManagedUserExternalId(xManagedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `WorkflowsAPI.UnarchiveWorkspaceWorkflow``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UnarchiveWorkspaceWorkflow`: WorkflowResponse
	fmt.Fprintf(os.Stdout, "Response from `WorkflowsAPI.UnarchiveWorkspaceWorkflow`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**workspaceId** | **string** | The workspace: the UUID of a workspace you belong to. A call made for one of your managed users (&#x60;X-Managed-User-Id&#x60;, or an editor session) always names your partner workspace, the one an editor session answers with (&#x60;workspaceId&#x60;): a managed user has no workspace of their own, and the id of any other workspace is answered 404 (&#x60;RESOURCE_WORKSPACE_NOT_FOUND&#x60;).  | 
**workflowId** | **string** | The workflow&#39;s id | 

### Other Parameters

Other parameters are passed through a pointer to a apiUnarchiveWorkspaceWorkflowRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **xManagedUserId** | **string** | The id Widgetic gave the managed user (&#x60;POST /managed-users&#x60;). Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 
 **xManagedUserExternalId** | **string** | Your own id for the managed user (its &#x60;externalId&#x60;), when you do not keep Widgetic&#39;s. Makes this call for one of your managed users, so that a mistake in your own code cannot reach another customer&#39;s work. Send this header, or the other one, never both. Left out, the call works on your whole account, as it always has. With it, the call reaches only that user&#39;s compositions, workflows, A/B tests and translations: a list shows only theirs, one the call makes is filed under them, and one of another user, or one that does not exist, answers &#x60;404&#x60; (the same answer, so the call cannot be used to find out what another customer has). A managed user that is not yours answers &#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;. What the call makes is filed in the managed user&#39;s own project (the hidden project made with the user, &#x60;projectId&#x60; of the managed user), and the call reaches no other project; a user that has none yet answers &#x60;404&#x60; with &#x60;MANAGED_USER_PROJECT_NOT_FOUND&#x60;, and a key limited to some projects cannot send this header (&#x60;403&#x60;, &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;). An empty, repeated or malformed header is &#x60;400&#x60; with &#x60;MANAGED_USER_SCOPE_INVALID&#x60;; an empty header is never read as no header. A call that is about the whole account, such as the list of your managed users, is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_ROUTE_NOT_AVAILABLE&#x60;: send it without the header. Only a partner&#39;s API key can send it, because only a partner has managed users: a call that is not made with an API key is refused with &#x60;403&#x60; and &#x60;MANAGED_USER_SCOPE_NOT_ALLOWED&#x60;, and an API key that is not a partner&#39;s finds no managed user (&#x60;404&#x60; with &#x60;MANAGED_USER_NOT_FOUND&#x60;). The header is a limit the call asks for: whoever holds the key can leave it out, so for a credential that a customer&#39;s browser holds, use an editor session. An &#x60;Idempotency-Key&#x60; is kept apart for each managed user. | 

### Return type

[**WorkflowResponse**](WorkflowResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

