# \OrganizationsAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddOrganizationDomain**](OrganizationsAPI.md#AddOrganizationDomain) | **Post** /organizations/{orgId}/domains | Add Organization Allowed Domain
[**DeleteOrganizationDomain**](OrganizationsAPI.md#DeleteOrganizationDomain) | **Delete** /organizations/{orgId}/domains/{domainId} | Delete Organization Allowed Domain
[**GetOrganizationDomains**](OrganizationsAPI.md#GetOrganizationDomains) | **Get** /organizations/{orgId}/domains | Get Organization Allowed Domains
[**UpdateOrganizationDomain**](OrganizationsAPI.md#UpdateOrganizationDomain) | **Put** /organizations/{orgId}/domains/{domainId} | Update Organization Allowed Domain



## AddOrganizationDomain

> AddOrganizationDomainResponse AddOrganizationDomain(ctx, orgId).AddDomainRequest(addDomainRequest).Execute()

Add Organization Allowed Domain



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
	orgId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	addDomainRequest := *openapiclient.NewAddDomainRequest("example.com") // AddDomainRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationsAPI.AddOrganizationDomain(context.Background(), orgId).AddDomainRequest(addDomainRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationsAPI.AddOrganizationDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AddOrganizationDomain`: AddOrganizationDomainResponse
	fmt.Fprintf(os.Stdout, "Response from `OrganizationsAPI.AddOrganizationDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**orgId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiAddOrganizationDomainRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **addDomainRequest** | [**AddDomainRequest**](AddDomainRequest.md) |  | 

### Return type

[**AddOrganizationDomainResponse**](AddOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteOrganizationDomain

> DeleteOrganizationDomainResponse DeleteOrganizationDomain(ctx, orgId, domainId).Execute()

Delete Organization Allowed Domain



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
	orgId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	domainId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Domain ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationsAPI.DeleteOrganizationDomain(context.Background(), orgId, domainId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationsAPI.DeleteOrganizationDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteOrganizationDomain`: DeleteOrganizationDomainResponse
	fmt.Fprintf(os.Stdout, "Response from `OrganizationsAPI.DeleteOrganizationDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**orgId** | **string** | Organization ID | 
**domainId** | **string** | Domain ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteOrganizationDomainRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**DeleteOrganizationDomainResponse**](DeleteOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetOrganizationDomains

> GetOrganizationDomains200Response GetOrganizationDomains(ctx, orgId).Execute()

Get Organization Allowed Domains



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
	orgId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationsAPI.GetOrganizationDomains(context.Background(), orgId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationsAPI.GetOrganizationDomains``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetOrganizationDomains`: GetOrganizationDomains200Response
	fmt.Fprintf(os.Stdout, "Response from `OrganizationsAPI.GetOrganizationDomains`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**orgId** | **string** | Organization ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetOrganizationDomainsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetOrganizationDomains200Response**](GetOrganizationDomains200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateOrganizationDomain

> UpdateOrganizationDomainResponse UpdateOrganizationDomain(ctx, orgId, domainId).UpdateDomainRequest(updateDomainRequest).Execute()

Update Organization Allowed Domain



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
	orgId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Organization ID
	domainId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Domain ID
	updateDomainRequest := *openapiclient.NewUpdateDomainRequest("example.com") // UpdateDomainRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.OrganizationsAPI.UpdateOrganizationDomain(context.Background(), orgId, domainId).UpdateDomainRequest(updateDomainRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `OrganizationsAPI.UpdateOrganizationDomain``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateOrganizationDomain`: UpdateOrganizationDomainResponse
	fmt.Fprintf(os.Stdout, "Response from `OrganizationsAPI.UpdateOrganizationDomain`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**orgId** | **string** | Organization ID | 
**domainId** | **string** | Domain ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateOrganizationDomainRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updateDomainRequest** | [**UpdateDomainRequest**](UpdateDomainRequest.md) |  | 

### Return type

[**UpdateOrganizationDomainResponse**](UpdateOrganizationDomainResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

