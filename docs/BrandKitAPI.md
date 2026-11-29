# \BrandKitAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteBrandKit**](BrandKitAPI.md#DeleteBrandKit) | **Delete** /brand-kit | Reset the Brand Kit to the default
[**DeleteBrandKitAsset**](BrandKitAPI.md#DeleteBrandKitAsset) | **Delete** /brand-kit/assets/{assetId} | Remove a font or icon from the Brand Kit
[**GetBrandKit**](BrandKitAPI.md#GetBrandKit) | **Get** /brand-kit | The Brand Kit of the current workspace
[**PatchBrandKit**](BrandKitAPI.md#PatchBrandKit) | **Patch** /brand-kit | Change part of the Brand Kit
[**PatchBrandKitAsset**](BrandKitAPI.md#PatchBrandKitAsset) | **Patch** /brand-kit/assets/{assetId} | Rename an icon or relabel a font variant
[**PostBrandKitFont**](BrandKitAPI.md#PostBrandKitFont) | **Post** /brand-kit/fonts | Upload a font file to the Brand Kit
[**PostBrandKitIcon**](BrandKitAPI.md#PostBrandKitIcon) | **Post** /brand-kit/icons | Add a named SVG icon to the Brand Kit
[**PutBrandKit**](BrandKitAPI.md#PutBrandKit) | **Put** /brand-kit | Save Brand Kit tokens



## DeleteBrandKit

> BrandKitViewResponse DeleteBrandKit(ctx).OrganizationId(organizationId).Execute()

Reset the Brand Kit to the default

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
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.DeleteBrandKit(context.Background()).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.DeleteBrandKit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteBrandKit`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.DeleteBrandKit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiDeleteBrandKitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteBrandKitAsset

> BrandKitViewResponse DeleteBrandKitAsset(ctx, assetId).OrganizationId(organizationId).Execute()

Remove a font or icon from the Brand Kit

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
	assetId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.DeleteBrandKitAsset(context.Background(), assetId).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.DeleteBrandKitAsset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteBrandKitAsset`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.DeleteBrandKitAsset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**assetId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteBrandKitAssetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **organizationId** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBrandKit

> BrandKitViewResponse GetBrandKit(ctx).OrganizationId(organizationId).Execute()

The Brand Kit of the current workspace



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
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | An organisation's kit; omit for the caller's current workspace. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.GetBrandKit(context.Background()).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.GetBrandKit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBrandKit`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.GetBrandKit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBrandKitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **organizationId** | **string** | An organisation&#39;s kit; omit for the caller&#39;s current workspace. | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PatchBrandKit

> BrandKitViewResponse PatchBrandKit(ctx).PatchBrandKitRequest(patchBrandKitRequest).OrganizationId(organizationId).Execute()

Change part of the Brand Kit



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
	patchBrandKitRequest := *openapiclient.NewPatchBrandKitRequest() // PatchBrandKitRequest | 
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.PatchBrandKit(context.Background()).PatchBrandKitRequest(patchBrandKitRequest).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.PatchBrandKit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PatchBrandKit`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.PatchBrandKit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPatchBrandKitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **patchBrandKitRequest** | [**PatchBrandKitRequest**](PatchBrandKitRequest.md) |  | 
 **organizationId** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PatchBrandKitAsset

> BrandKitViewResponse PatchBrandKitAsset(ctx, assetId).PatchBrandKitAssetRequest(patchBrandKitAssetRequest).OrganizationId(organizationId).Execute()

Rename an icon or relabel a font variant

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
	assetId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	patchBrandKitAssetRequest := *openapiclient.NewPatchBrandKitAssetRequest() // PatchBrandKitAssetRequest | 
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.PatchBrandKitAsset(context.Background(), assetId).PatchBrandKitAssetRequest(patchBrandKitAssetRequest).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.PatchBrandKitAsset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PatchBrandKitAsset`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.PatchBrandKitAsset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**assetId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiPatchBrandKitAssetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **patchBrandKitAssetRequest** | [**PatchBrandKitAssetRequest**](PatchBrandKitAssetRequest.md) |  | 
 **organizationId** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostBrandKitFont

> BrandKitViewResponse PostBrandKitFont(ctx).File(file).Family(family).Weight(weight).OrganizationId(organizationId).Style(style).Execute()

Upload a font file to the Brand Kit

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
	file := os.NewFile(1234, "some_file") // *os.File | 
	family := "family_example" // string | 
	weight := int32(56) // int32 | 
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)
	style := "style_example" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.PostBrandKitFont(context.Background()).File(file).Family(family).Weight(weight).OrganizationId(organizationId).Style(style).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.PostBrandKitFont``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostBrandKitFont`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.PostBrandKitFont`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostBrandKitFontRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | ***os.File** |  | 
 **family** | **string** |  | 
 **weight** | **int32** |  | 
 **organizationId** | **string** |  | 
 **style** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PostBrandKitIcon

> BrandKitViewResponse PostBrandKitIcon(ctx).PostBrandKitIconRequest(postBrandKitIconRequest).OrganizationId(organizationId).Execute()

Add a named SVG icon to the Brand Kit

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
	postBrandKitIconRequest := *openapiclient.NewPostBrandKitIconRequest("Name_example", "Svg_example") // PostBrandKitIconRequest | 
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.PostBrandKitIcon(context.Background()).PostBrandKitIconRequest(postBrandKitIconRequest).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.PostBrandKitIcon``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PostBrandKitIcon`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.PostBrandKitIcon`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPostBrandKitIconRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **postBrandKitIconRequest** | [**PostBrandKitIconRequest**](PostBrandKitIconRequest.md) |  | 
 **organizationId** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PutBrandKit

> BrandKitViewResponse PutBrandKit(ctx).PutBrandKitRequest(putBrandKitRequest).OrganizationId(organizationId).Execute()

Save Brand Kit tokens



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
	putBrandKitRequest := *openapiclient.NewPutBrandKitRequest(*openapiclient.NewBrandKitTokens([]openapiclient.BrandColor{*openapiclient.NewBrandColor("Name_example", "Hex_example")}, *openapiclient.NewBrandKitTokensFonts(), *openapiclient.NewBrandSpacing(int32(123), int32(123), int32(123), int32(123), int32(123), int32(123), int32(123), int32(123)))) // PutBrandKitRequest | 
	organizationId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string |  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.BrandKitAPI.PutBrandKit(context.Background()).PutBrandKitRequest(putBrandKitRequest).OrganizationId(organizationId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `BrandKitAPI.PutBrandKit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PutBrandKit`: BrandKitViewResponse
	fmt.Fprintf(os.Stdout, "Response from `BrandKitAPI.PutBrandKit`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiPutBrandKitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **putBrandKitRequest** | [**PutBrandKitRequest**](PutBrandKitRequest.md) |  | 
 **organizationId** | **string** |  | 

### Return type

[**BrandKitViewResponse**](BrandKitViewResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

