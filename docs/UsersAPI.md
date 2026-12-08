# \UsersAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ConfirmUserAdapterConnection**](UsersAPI.md#ConfirmUserAdapterConnection) | **Post** /users/{userId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm an adapter address with the code that was emailed to it
[**GetUserAdapterConnections**](UsersAPI.md#GetUserAdapterConnections) | **Get** /users/{userId}/adapter-connections | See which adapter keys an account has connected
[**RemoveUserAdapterConnection**](UsersAPI.md#RemoveUserAdapterConnection) | **Delete** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from an account
[**SetUserAdapterConnection**](UsersAPI.md#SetUserAdapterConnection) | **Put** /users/{userId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to an account



## ConfirmUserAdapterConnection

> AdapterConnectionResponse ConfirmUserAdapterConnection(ctx, userId, adapterId, credentialKey).ConfirmAdapterConnectionRequest(confirmAdapterConnectionRequest).Execute()

Confirm an adapter address with the code that was emailed to it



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
	userId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The account that keeps the address. For your own, your own user id
	adapterId := "adapterId_example" // string | The adapter the address is for
	credentialKey := "credentialKey_example" // string | The credential's name within the adapter
	confirmAdapterConnectionRequest := *openapiclient.NewConfirmAdapterConnectionRequest("123456") // ConfirmAdapterConnectionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UsersAPI.ConfirmUserAdapterConnection(context.Background(), userId, adapterId, credentialKey).ConfirmAdapterConnectionRequest(confirmAdapterConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UsersAPI.ConfirmUserAdapterConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConfirmUserAdapterConnection`: AdapterConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `UsersAPI.ConfirmUserAdapterConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userId** | **string** | The account that keeps the address. For your own, your own user id | 
**adapterId** | **string** | The adapter the address is for | 
**credentialKey** | **string** | The credential&#39;s name within the adapter | 

### Other Parameters

Other parameters are passed through a pointer to a apiConfirmUserAdapterConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **confirmAdapterConnectionRequest** | [**ConfirmAdapterConnectionRequest**](ConfirmAdapterConnectionRequest.md) |  | 

### Return type

[**AdapterConnectionResponse**](AdapterConnectionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetUserAdapterConnections

> AdapterConnectionListResponse GetUserAdapterConnections(ctx, userId).Execute()

See which adapter keys an account has connected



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
	userId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The account whose adapter keys to list. For your own, your own user id

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UsersAPI.GetUserAdapterConnections(context.Background(), userId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UsersAPI.GetUserAdapterConnections``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetUserAdapterConnections`: AdapterConnectionListResponse
	fmt.Fprintf(os.Stdout, "Response from `UsersAPI.GetUserAdapterConnections`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userId** | **string** | The account whose adapter keys to list. For your own, your own user id | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetUserAdapterConnectionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AdapterConnectionListResponse**](AdapterConnectionListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemoveUserAdapterConnection

> AdapterConnectionRemovalResponse RemoveUserAdapterConnection(ctx, userId, adapterId, credentialKey).Execute()

Remove an adapter key from an account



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
	userId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The account that keeps the key. For your own, your own user id
	adapterId := "adapterId_example" // string | The adapter the key is for
	credentialKey := "credentialKey_example" // string | The key's name within the adapter

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UsersAPI.RemoveUserAdapterConnection(context.Background(), userId, adapterId, credentialKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UsersAPI.RemoveUserAdapterConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemoveUserAdapterConnection`: AdapterConnectionRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `UsersAPI.RemoveUserAdapterConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userId** | **string** | The account that keeps the key. For your own, your own user id | 
**adapterId** | **string** | The adapter the key is for | 
**credentialKey** | **string** | The key&#39;s name within the adapter | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemoveUserAdapterConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**AdapterConnectionRemovalResponse**](AdapterConnectionRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetUserAdapterConnection

> AdapterConnectionResponse SetUserAdapterConnection(ctx, userId, adapterId, credentialKey).SetAdapterConnectionRequest(setAdapterConnectionRequest).Execute()

Connect an adapter key to an account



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
	userId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The account that keeps the key. For your own, your own user id
	adapterId := "adapterId_example" // string | The adapter the key is for
	credentialKey := "credentialKey_example" // string | The key's name within the adapter
	setAdapterConnectionRequest := *openapiclient.NewSetAdapterConnectionRequest("YOUR_PROVIDER_KEY") // SetAdapterConnectionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.UsersAPI.SetUserAdapterConnection(context.Background(), userId, adapterId, credentialKey).SetAdapterConnectionRequest(setAdapterConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `UsersAPI.SetUserAdapterConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetUserAdapterConnection`: AdapterConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `UsersAPI.SetUserAdapterConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**userId** | **string** | The account that keeps the key. For your own, your own user id | 
**adapterId** | **string** | The adapter the key is for | 
**credentialKey** | **string** | The key&#39;s name within the adapter | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetUserAdapterConnectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **setAdapterConnectionRequest** | [**SetAdapterConnectionRequest**](SetAdapterConnectionRequest.md) |  | 

### Return type

[**AdapterConnectionResponse**](AdapterConnectionResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

