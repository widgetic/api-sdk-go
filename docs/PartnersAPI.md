# \PartnersAPI

All URIs are relative to *https://api.widgetic.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddPartnerDemoContent**](PartnersAPI.md#AddPartnerDemoContent) | **Post** /partners/{partnerId}/demo-content | Add a file to the demo content of a partner
[**ConfirmPartnerAdapterConnection**](PartnersAPI.md#ConfirmPartnerAdapterConnection) | **Post** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey}/confirm | Confirm a partner&#39;s adapter address with the code that was emailed to it
[**CreatePartnerExtraCreditsInvoice**](PartnersAPI.md#CreatePartnerExtraCreditsInvoice) | **Post** /partners/{partnerId}/credits/extra-invoice | Buy extra credits for a partner
[**GetMyPartners**](PartnersAPI.md#GetMyPartners) | **Get** /partners/mine | Find the partner you administer
[**GetPartnerAdapterConnections**](PartnersAPI.md#GetPartnerAdapterConnections) | **Get** /partners/{partnerId}/adapter-connections | See which adapter keys a partner has connected
[**GetPartnerAnalyticsByManagedUser**](PartnersAPI.md#GetPartnerAnalyticsByManagedUser) | **Get** /partners/{partnerId}/analytics/managed-users | What each managed user&#39;s widgets did
[**GetPartnerAnalyticsSummary**](PartnersAPI.md#GetPartnerAnalyticsSummary) | **Get** /partners/{partnerId}/analytics/summary | What was done with a partner&#39;s published widgets
[**GetPartnerAnalyticsTimeline**](PartnersAPI.md#GetPartnerAnalyticsTimeline) | **Get** /partners/{partnerId}/analytics/timeline | What was done with a partner&#39;s widgets, day by day
[**GetPartnerAnalyticsTopWidgets**](PartnersAPI.md#GetPartnerAnalyticsTopWidgets) | **Get** /partners/{partnerId}/analytics/top-widgets | Which widgets were viewed the most
[**GetPartnerBillingOverview**](PartnersAPI.md#GetPartnerBillingOverview) | **Get** /partners/{partnerId}/billing-overview | Get comprehensive partner billing overview
[**GetPartnerContract**](PartnersAPI.md#GetPartnerContract) | **Get** /partners/{partnerId}/contract | Get a partner&#39;s contract
[**GetPartnerCreditBalance**](PartnersAPI.md#GetPartnerCreditBalance) | **Get** /partners/{partnerId}/credits/balance | Get partner credit balance
[**GetPartnerCreditTransactions**](PartnersAPI.md#GetPartnerCreditTransactions) | **Get** /partners/{partnerId}/credits/transactions | Get partner credit transaction history
[**GetPartnerDataDatabase**](PartnersAPI.md#GetPartnerDataDatabase) | **Get** /partners/{partnerId}/data-database | See the Neon database a partner keeps the data of its compositions in
[**GetPartnerDesignDefaults**](PartnersAPI.md#GetPartnerDesignDefaults) | **Get** /partners/{partnerId}/design-defaults | Read partner-wide design defaults
[**GetPartnerEntryContextSigning**](PartnersAPI.md#GetPartnerEntryContextSigning) | **Get** /partners/{partnerId}/entry-context-signing | See how the context of your embeds is signed
[**GetPartnerNotificationSettings**](PartnersAPI.md#GetPartnerNotificationSettings) | **Get** /partners/{partnerId}/notifications/settings | Where your notifications go
[**GetPartnerStorageDestination**](PartnersAPI.md#GetPartnerStorageDestination) | **Get** /partners/{partnerId}/storage | Get where a partner&#39;s uploaded files are stored
[**GetPartnerStorageUsage**](PartnersAPI.md#GetPartnerStorageUsage) | **Get** /partners/{partnerId}/storage/usage | What a partner&#39;s customers store
[**ListPartnerDemoContent**](PartnersAPI.md#ListPartnerDemoContent) | **Get** /partners/{partnerId}/demo-content | List the demo content a partner sets for its customers&#39; widgets
[**ListPartnerNotificationDeliveries**](PartnersAPI.md#ListPartnerNotificationDeliveries) | **Get** /partners/{partnerId}/notifications/deliveries | How your notifications reached you
[**ListPartnerNotifications**](PartnersAPI.md#ListPartnerNotifications) | **Get** /partners/{partnerId}/notifications | What your partner account was told
[**ListPartnerPresets**](PartnersAPI.md#ListPartnerPresets) | **Get** /partners/{partnerId}/presets | List the widgets a partner offers as presets
[**ListPartnerWorkflowPresets**](PartnersAPI.md#ListPartnerWorkflowPresets) | **Get** /partners/{partnerId}/workflow-presets | List the workflows a partner offers as places to start
[**RemovePartnerAdapterConnection**](PartnersAPI.md#RemovePartnerAdapterConnection) | **Delete** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey} | Remove an adapter key from a partner
[**RemovePartnerDataDatabase**](PartnersAPI.md#RemovePartnerDataDatabase) | **Delete** /partners/{partnerId}/data-database | Stop keeping the data of a partner&#39;s compositions in its own database
[**RemovePartnerDemoContent**](PartnersAPI.md#RemovePartnerDemoContent) | **Delete** /partners/{partnerId}/demo-content/{itemId} | Remove an item from the demo content of a partner
[**RemovePartnerPreset**](PartnersAPI.md#RemovePartnerPreset) | **Delete** /partners/{partnerId}/presets/{key} | Take a widget off the partner&#39;s presets
[**RemovePartnerStorageDestination**](PartnersAPI.md#RemovePartnerStorageDestination) | **Delete** /partners/{partnerId}/storage | Stop storing a partner&#39;s uploaded files in its own bucket
[**RemovePartnerWorkflowPreset**](PartnersAPI.md#RemovePartnerWorkflowPreset) | **Delete** /partners/{partnerId}/workflow-presets/{key} | Stop offering a workflow as a place to start
[**ReplayPartnerNotificationDelivery**](PartnersAPI.md#ReplayPartnerNotificationDelivery) | **Post** /partners/{partnerId}/notifications/deliveries/{deliveryId}/replay | Send a webhook delivery again
[**RotatePartnerEntryContextSecret**](PartnersAPI.md#RotatePartnerEntryContextSecret) | **Post** /partners/{partnerId}/entry-context-signing/secret | Make a secret to sign the context of your embeds
[**RotatePartnerWebhookSecret**](PartnersAPI.md#RotatePartnerWebhookSecret) | **Post** /partners/{partnerId}/notifications/webhook-secret | Make a new secret for your webhook
[**SendPartnerNotificationTestEvent**](PartnersAPI.md#SendPartnerNotificationTestEvent) | **Post** /partners/{partnerId}/notifications/test-event | Send a test event to your webhook
[**SetPartnerAdapterConnection**](PartnersAPI.md#SetPartnerAdapterConnection) | **Put** /partners/{partnerId}/adapter-connections/{adapterId}/{credentialKey} | Connect an adapter key to a partner
[**SetPartnerDataDatabase**](PartnersAPI.md#SetPartnerDataDatabase) | **Put** /partners/{partnerId}/data-database | Keep the data of a partner&#39;s compositions in a Neon database of its own
[**SetPartnerDesignDefaults**](PartnersAPI.md#SetPartnerDesignDefaults) | **Put** /partners/{partnerId}/design-defaults | Set or clear partner-wide design defaults
[**SetPartnerPreset**](PartnersAPI.md#SetPartnerPreset) | **Put** /partners/{partnerId}/presets/{key} | Make a widget a preset, or replace a preset
[**SetPartnerStorageDestination**](PartnersAPI.md#SetPartnerStorageDestination) | **Put** /partners/{partnerId}/storage | Set where a partner&#39;s uploaded files are stored
[**SetPartnerWorkflowPreset**](PartnersAPI.md#SetPartnerWorkflowPreset) | **Put** /partners/{partnerId}/workflow-presets/{key} | Offer a workflow as a place to start, or replace what a key offers
[**UpdatePartnerDemoContent**](PartnersAPI.md#UpdatePartnerDemoContent) | **Patch** /partners/{partnerId}/demo-content/{itemId} | Change an item of the demo content of a partner
[**UpdatePartnerEntryContextSigning**](PartnersAPI.md#UpdatePartnerEntryContextSigning) | **Put** /partners/{partnerId}/entry-context-signing | Require a signed context, or stop requiring it
[**UpdatePartnerNotificationSettings**](PartnersAPI.md#UpdatePartnerNotificationSettings) | **Put** /partners/{partnerId}/notifications/settings | Choose where your notifications go
[**VerifyPartnerDataDatabase**](PartnersAPI.md#VerifyPartnerDataDatabase) | **Post** /partners/{partnerId}/data-database/verify | Check that a partner&#39;s own database still works
[**VerifyPartnerStorageDestination**](PartnersAPI.md#VerifyPartnerStorageDestination) | **Post** /partners/{partnerId}/storage/verify | Check that a partner&#39;s storage destination still works



## AddPartnerDemoContent

> PartnerDemoItemResponse AddPartnerDemoContent(ctx, partnerId).AddPartnerDemoContentRequest(addPartnerDemoContentRequest).Execute()

Add a file to the demo content of a partner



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose demo content to add to
	addPartnerDemoContentRequest := *openapiclient.NewAddPartnerDemoContentRequest("UploadId_example") // AddPartnerDemoContentRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.AddPartnerDemoContent(context.Background(), partnerId).AddPartnerDemoContentRequest(addPartnerDemoContentRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.AddPartnerDemoContent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `AddPartnerDemoContent`: PartnerDemoItemResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.AddPartnerDemoContent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose demo content to add to | 

### Other Parameters

Other parameters are passed through a pointer to a apiAddPartnerDemoContentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **addPartnerDemoContentRequest** | [**AddPartnerDemoContentRequest**](AddPartnerDemoContentRequest.md) |  | 

### Return type

[**PartnerDemoItemResponse**](PartnerDemoItemResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ConfirmPartnerAdapterConnection

> AdapterConnectionResponse ConfirmPartnerAdapterConnection(ctx, partnerId, adapterId, credentialKey).ConfirmAdapterConnectionRequest(confirmAdapterConnectionRequest).Execute()

Confirm a partner's adapter address with the code that was emailed to it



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner that keeps the address
	adapterId := "adapterId_example" // string | The adapter the address is for
	credentialKey := "credentialKey_example" // string | The credential's name within the adapter
	confirmAdapterConnectionRequest := *openapiclient.NewConfirmAdapterConnectionRequest("123456") // ConfirmAdapterConnectionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ConfirmPartnerAdapterConnection(context.Background(), partnerId, adapterId, credentialKey).ConfirmAdapterConnectionRequest(confirmAdapterConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ConfirmPartnerAdapterConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ConfirmPartnerAdapterConnection`: AdapterConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ConfirmPartnerAdapterConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner that keeps the address | 
**adapterId** | **string** | The adapter the address is for | 
**credentialKey** | **string** | The credential&#39;s name within the adapter | 

### Other Parameters

Other parameters are passed through a pointer to a apiConfirmPartnerAdapterConnectionRequest struct via the builder pattern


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


## CreatePartnerExtraCreditsInvoice

> PartnerExtraCreditsInvoiceResponse CreatePartnerExtraCreditsInvoice(ctx, partnerId).IdempotencyKey(idempotencyKey).RequestExtraCredits(requestExtraCredits).Execute()

Buy extra credits for a partner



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Partner ID
	idempotencyKey := "idempotencyKey_example" // string | A key of your own for this purchase, so that a retry cannot make a second invoice
	requestExtraCredits := *openapiclient.NewRequestExtraCredits(float32(250)) // RequestExtraCredits | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.CreatePartnerExtraCreditsInvoice(context.Background(), partnerId).IdempotencyKey(idempotencyKey).RequestExtraCredits(requestExtraCredits).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.CreatePartnerExtraCreditsInvoice``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreatePartnerExtraCreditsInvoice`: PartnerExtraCreditsInvoiceResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.CreatePartnerExtraCreditsInvoice`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | Partner ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiCreatePartnerExtraCreditsInvoiceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | A key of your own for this purchase, so that a retry cannot make a second invoice | 
 **requestExtraCredits** | [**RequestExtraCredits**](RequestExtraCredits.md) |  | 

### Return type

[**PartnerExtraCreditsInvoiceResponse**](PartnerExtraCreditsInvoiceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMyPartners

> MyPartnersResponse GetMyPartners(ctx).Execute()

Find the partner you administer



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
	resp, r, err := apiClient.PartnersAPI.GetMyPartners(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetMyPartners``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMyPartners`: MyPartnersResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetMyPartners`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetMyPartnersRequest struct via the builder pattern


### Return type

[**MyPartnersResponse**](MyPartnersResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAdapterConnections

> AdapterConnectionListResponse GetPartnerAdapterConnections(ctx, partnerId).Execute()

See which adapter keys a partner has connected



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose adapter keys to list

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerAdapterConnections(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerAdapterConnections``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAdapterConnections`: AdapterConnectionListResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerAdapterConnections`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose adapter keys to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerAdapterConnectionsRequest struct via the builder pattern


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


## GetPartnerAnalyticsByManagedUser

> PartnerAnalyticsByManagedUserResponse GetPartnerAnalyticsByManagedUser(ctx, partnerId).StartDate(startDate).EndDate(endDate).Limit(limit).Offset(offset).Execute()

What each managed user's widgets did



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose managed users to report on
	startDate := "startDate_example" // string | Start of the period, included. An ISO 8601 date (`2026-10-01`) or date-time with its offset. Default 30 days before `endDate`.  (optional)
	endDate := "endDate_example" // string | End of the period, not included, in the same forms. Default now. At most 366 days after `startDate`. (optional)
	limit := int32(56) // int32 | How many managed users to list at most (optional) (default to 50)
	offset := int32(56) // int32 | How many managed users to skip (optional) (default to 0)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerAnalyticsByManagedUser(context.Background(), partnerId).StartDate(startDate).EndDate(endDate).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerAnalyticsByManagedUser``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAnalyticsByManagedUser`: PartnerAnalyticsByManagedUserResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerAnalyticsByManagedUser`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose managed users to report on | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerAnalyticsByManagedUserRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **string** | Start of the period, included. An ISO 8601 date (&#x60;2026-10-01&#x60;) or date-time with its offset. Default 30 days before &#x60;endDate&#x60;.  | 
 **endDate** | **string** | End of the period, not included, in the same forms. Default now. At most 366 days after &#x60;startDate&#x60;. | 
 **limit** | **int32** | How many managed users to list at most | [default to 50]
 **offset** | **int32** | How many managed users to skip | [default to 0]

### Return type

[**PartnerAnalyticsByManagedUserResponse**](PartnerAnalyticsByManagedUserResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAnalyticsSummary

> PartnerAnalyticsSummaryResponse GetPartnerAnalyticsSummary(ctx, partnerId).StartDate(startDate).EndDate(endDate).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Execute()

What was done with a partner's published widgets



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose widgets to report on
	startDate := "startDate_example" // string | Start of the period, included. An ISO 8601 date (`2026-10-01`) or date-time with its offset (`2026-10-01T08:00:00Z`). Default 30 days before `endDate`.  (optional)
	endDate := "endDate_example" // string | End of the period, not included, in the same forms. Default now. It must be after `startDate`, by at most 366 days.  (optional)
	managedUserId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Report only on this managed user (Widgetic's id for the user). Send this or `managedUserExternalId`, not both. (optional)
	managedUserExternalId := "managedUserExternalId_example" // string | Report only on the managed user you registered with this `externalId` (your own identifier for the user). Send this or `managedUserId`, not both. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerAnalyticsSummary(context.Background(), partnerId).StartDate(startDate).EndDate(endDate).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerAnalyticsSummary``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAnalyticsSummary`: PartnerAnalyticsSummaryResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerAnalyticsSummary`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose widgets to report on | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerAnalyticsSummaryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **string** | Start of the period, included. An ISO 8601 date (&#x60;2026-10-01&#x60;) or date-time with its offset (&#x60;2026-10-01T08:00:00Z&#x60;). Default 30 days before &#x60;endDate&#x60;.  | 
 **endDate** | **string** | End of the period, not included, in the same forms. Default now. It must be after &#x60;startDate&#x60;, by at most 366 days.  | 
 **managedUserId** | **string** | Report only on this managed user (Widgetic&#39;s id for the user). Send this or &#x60;managedUserExternalId&#x60;, not both. | 
 **managedUserExternalId** | **string** | Report only on the managed user you registered with this &#x60;externalId&#x60; (your own identifier for the user). Send this or &#x60;managedUserId&#x60;, not both. | 

### Return type

[**PartnerAnalyticsSummaryResponse**](PartnerAnalyticsSummaryResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAnalyticsTimeline

> PartnerAnalyticsTimelineResponse GetPartnerAnalyticsTimeline(ctx, partnerId).StartDate(startDate).EndDate(endDate).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Execute()

What was done with a partner's widgets, day by day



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose widgets to report on
	startDate := "startDate_example" // string | Start of the period, included. An ISO 8601 date (`2026-10-01`) or date-time with its offset. Default 30 days before `endDate`.  (optional)
	endDate := "endDate_example" // string | End of the period, not included, in the same forms. Default now. At most 366 days after `startDate`. (optional)
	managedUserId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Report only on this managed user (Widgetic's id for the user). Send this or `managedUserExternalId`, not both. (optional)
	managedUserExternalId := "managedUserExternalId_example" // string | Report only on the managed user you registered with this `externalId`. Send this or `managedUserId`, not both. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerAnalyticsTimeline(context.Background(), partnerId).StartDate(startDate).EndDate(endDate).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerAnalyticsTimeline``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAnalyticsTimeline`: PartnerAnalyticsTimelineResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerAnalyticsTimeline`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose widgets to report on | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerAnalyticsTimelineRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **string** | Start of the period, included. An ISO 8601 date (&#x60;2026-10-01&#x60;) or date-time with its offset. Default 30 days before &#x60;endDate&#x60;.  | 
 **endDate** | **string** | End of the period, not included, in the same forms. Default now. At most 366 days after &#x60;startDate&#x60;. | 
 **managedUserId** | **string** | Report only on this managed user (Widgetic&#39;s id for the user). Send this or &#x60;managedUserExternalId&#x60;, not both. | 
 **managedUserExternalId** | **string** | Report only on the managed user you registered with this &#x60;externalId&#x60;. Send this or &#x60;managedUserId&#x60;, not both. | 

### Return type

[**PartnerAnalyticsTimelineResponse**](PartnerAnalyticsTimelineResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerAnalyticsTopWidgets

> PartnerAnalyticsTopWidgetsResponse GetPartnerAnalyticsTopWidgets(ctx, partnerId).StartDate(startDate).EndDate(endDate).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Limit(limit).Execute()

Which widgets were viewed the most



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose widgets to report on
	startDate := "startDate_example" // string | Start of the period, included. An ISO 8601 date (`2026-10-01`) or date-time with its offset. Default 30 days before `endDate`.  (optional)
	endDate := "endDate_example" // string | End of the period, not included, in the same forms. Default now. At most 366 days after `startDate`. (optional)
	managedUserId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Report only on this managed user (Widgetic's id for the user). Send this or `managedUserExternalId`, not both. (optional)
	managedUserExternalId := "managedUserExternalId_example" // string | Report only on the managed user you registered with this `externalId`. Send this or `managedUserId`, not both. (optional)
	limit := int32(56) // int32 | How many widgets to list at most (optional) (default to 10)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerAnalyticsTopWidgets(context.Background(), partnerId).StartDate(startDate).EndDate(endDate).ManagedUserId(managedUserId).ManagedUserExternalId(managedUserExternalId).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerAnalyticsTopWidgets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerAnalyticsTopWidgets`: PartnerAnalyticsTopWidgetsResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerAnalyticsTopWidgets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose widgets to report on | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerAnalyticsTopWidgetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **startDate** | **string** | Start of the period, included. An ISO 8601 date (&#x60;2026-10-01&#x60;) or date-time with its offset. Default 30 days before &#x60;endDate&#x60;.  | 
 **endDate** | **string** | End of the period, not included, in the same forms. Default now. At most 366 days after &#x60;startDate&#x60;. | 
 **managedUserId** | **string** | Report only on this managed user (Widgetic&#39;s id for the user). Send this or &#x60;managedUserExternalId&#x60;, not both. | 
 **managedUserExternalId** | **string** | Report only on the managed user you registered with this &#x60;externalId&#x60;. Send this or &#x60;managedUserId&#x60;, not both. | 
 **limit** | **int32** | How many widgets to list at most | [default to 10]

### Return type

[**PartnerAnalyticsTopWidgetsResponse**](PartnerAnalyticsTopWidgetsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerBillingOverview

> GetPartnerBillingOverview200Response GetPartnerBillingOverview(ctx, partnerId).Execute()

Get comprehensive partner billing overview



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Partner ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerBillingOverview(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerBillingOverview``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerBillingOverview`: GetPartnerBillingOverview200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerBillingOverview`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | Partner ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerBillingOverviewRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**GetPartnerBillingOverview200Response**](GetPartnerBillingOverview200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerContract

> PartnerContractResponse GetPartnerContract(ctx, partnerId).Execute()

Get a partner's contract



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose contract to read

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerContract(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerContract``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerContract`: PartnerContractResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerContract`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose contract to read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerContractRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerContractResponse**](PartnerContractResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerCreditBalance

> AccountCreditBalanceResponse GetPartnerCreditBalance(ctx, partnerId).Execute()

Get partner credit balance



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Partner ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerCreditBalance(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerCreditBalance``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerCreditBalance`: AccountCreditBalanceResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerCreditBalance`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | Partner ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerCreditBalanceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**AccountCreditBalanceResponse**](AccountCreditBalanceResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerCreditTransactions

> AccountCreditTransactionListResponse GetPartnerCreditTransactions(ctx, partnerId).Limit(limit).Offset(offset).Type_(type_).Execute()

Get partner credit transaction history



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | Partner ID
	limit := int32(56) // int32 | Number of transactions to return (optional) (default to 20)
	offset := int32(56) // int32 | Number of transactions to skip (optional) (default to 0)
	type_ := "type__example" // string | Only entries of this type, for instance `debit` for the credits spent. The types are listed on `AccountCreditTransaction`.  (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerCreditTransactions(context.Background(), partnerId).Limit(limit).Offset(offset).Type_(type_).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerCreditTransactions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerCreditTransactions`: AccountCreditTransactionListResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerCreditTransactions`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | Partner ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerCreditTransactionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** | Number of transactions to return | [default to 20]
 **offset** | **int32** | Number of transactions to skip | [default to 0]
 **type_** | **string** | Only entries of this type, for instance &#x60;debit&#x60; for the credits spent. The types are listed on &#x60;AccountCreditTransaction&#x60;.  | 

### Return type

[**AccountCreditTransactionListResponse**](AccountCreditTransactionListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerDataDatabase

> PartnerDataDatabaseResponse GetPartnerDataDatabase(ctx, partnerId).Execute()

See the Neon database a partner keeps the data of its compositions in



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose database to read

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerDataDatabase(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerDataDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerDataDatabase`: PartnerDataDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerDataDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose database to read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerDataDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerDataDatabaseResponse**](PartnerDataDatabaseResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerDesignDefaults

> DesignDefaultsResponse GetPartnerDesignDefaults(ctx, partnerId).Execute()

Read partner-wide design defaults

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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerDesignDefaults(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerDesignDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerDesignDefaults`: DesignDefaultsResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerDesignDefaults`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerDesignDefaultsRequest struct via the builder pattern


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


## GetPartnerEntryContextSigning

> PartnerEntryContextSigningResponse GetPartnerEntryContextSigning(ctx, partnerId).Execute()

See how the context of your embeds is signed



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose context signing to read

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerEntryContextSigning(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerEntryContextSigning``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerEntryContextSigning`: PartnerEntryContextSigningResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerEntryContextSigning`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose context signing to read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerEntryContextSigningRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerEntryContextSigningResponse**](PartnerEntryContextSigningResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerNotificationSettings

> PartnerNotificationSettingsResponse GetPartnerNotificationSettings(ctx, partnerId).Execute()

Where your notifications go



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose notification settings to read

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerNotificationSettings(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerNotificationSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerNotificationSettings`: PartnerNotificationSettingsResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerNotificationSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose notification settings to read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerNotificationSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerNotificationSettingsResponse**](PartnerNotificationSettingsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerStorageDestination

> PartnerStorageDestinationResponse GetPartnerStorageDestination(ctx, partnerId).Execute()

Get where a partner's uploaded files are stored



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose storage destination to read

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerStorageDestination(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerStorageDestination``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerStorageDestination`: PartnerStorageDestinationResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerStorageDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose storage destination to read | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerStorageDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerStorageDestinationResponse**](PartnerStorageDestinationResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPartnerStorageUsage

> PartnerStorageUsageResponse GetPartnerStorageUsage(ctx, partnerId).Limit(limit).Offset(offset).Execute()

What a partner's customers store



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose storage to report on
	limit := int32(56) // int32 | How many managed users to list at most (optional) (default to 50)
	offset := int32(56) // int32 | How many managed users to skip (optional) (default to 0)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.GetPartnerStorageUsage(context.Background(), partnerId).Limit(limit).Offset(offset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.GetPartnerStorageUsage``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPartnerStorageUsage`: PartnerStorageUsageResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.GetPartnerStorageUsage`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose storage to report on | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPartnerStorageUsageRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** | How many managed users to list at most | [default to 50]
 **offset** | **int32** | How many managed users to skip | [default to 0]

### Return type

[**PartnerStorageUsageResponse**](PartnerStorageUsageResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerDemoContent

> ListPartnerDemoContent200Response ListPartnerDemoContent(ctx, partnerId).Execute()

List the demo content a partner sets for its customers' widgets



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose demo content to list

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ListPartnerDemoContent(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ListPartnerDemoContent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerDemoContent`: ListPartnerDemoContent200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ListPartnerDemoContent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose demo content to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPartnerDemoContentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListPartnerDemoContent200Response**](ListPartnerDemoContent200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerNotificationDeliveries

> PartnerNotificationDeliveryLogResponse ListPartnerNotificationDeliveries(ctx, partnerId).Limit(limit).Execute()

How your notifications reached you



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose deliveries to list
	limit := int32(56) // int32 | How many deliveries to list at most (optional) (default to 100)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ListPartnerNotificationDeliveries(context.Background(), partnerId).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ListPartnerNotificationDeliveries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerNotificationDeliveries`: PartnerNotificationDeliveryLogResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ListPartnerNotificationDeliveries`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose deliveries to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPartnerNotificationDeliveriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** | How many deliveries to list at most | [default to 100]

### Return type

[**PartnerNotificationDeliveryLogResponse**](PartnerNotificationDeliveryLogResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerNotifications

> PartnerNotificationPageResponse ListPartnerNotifications(ctx, partnerId).Limit(limit).Before(before).Execute()

What your partner account was told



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose notifications to list
	limit := int32(56) // int32 | How many notifications to list at most (optional) (default to 20)
	before := time.Now() // time.Time | Only the notifications made before this moment. Give the `nextBefore` of the previous page. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ListPartnerNotifications(context.Background(), partnerId).Limit(limit).Before(before).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ListPartnerNotifications``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerNotifications`: PartnerNotificationPageResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ListPartnerNotifications`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose notifications to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPartnerNotificationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **limit** | **int32** | How many notifications to list at most | [default to 20]
 **before** | **time.Time** | Only the notifications made before this moment. Give the &#x60;nextBefore&#x60; of the previous page. | 

### Return type

[**PartnerNotificationPageResponse**](PartnerNotificationPageResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerPresets

> ListPartnerPresets200Response ListPartnerPresets(ctx, partnerId).Execute()

List the widgets a partner offers as presets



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose presets to list

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ListPartnerPresets(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ListPartnerPresets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerPresets`: ListPartnerPresets200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ListPartnerPresets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose presets to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPartnerPresetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListPartnerPresets200Response**](ListPartnerPresets200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ListPartnerWorkflowPresets

> ListPartnerWorkflowPresets200Response ListPartnerWorkflowPresets(ctx, partnerId).Execute()

List the workflows a partner offers as places to start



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose starting points to list

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ListPartnerWorkflowPresets(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ListPartnerWorkflowPresets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ListPartnerWorkflowPresets`: ListPartnerWorkflowPresets200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ListPartnerWorkflowPresets`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose starting points to list | 

### Other Parameters

Other parameters are passed through a pointer to a apiListPartnerWorkflowPresetsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**ListPartnerWorkflowPresets200Response**](ListPartnerWorkflowPresets200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePartnerAdapterConnection

> AdapterConnectionRemovalResponse RemovePartnerAdapterConnection(ctx, partnerId, adapterId, credentialKey).Execute()

Remove an adapter key from a partner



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner that keeps the key
	adapterId := "adapterId_example" // string | The adapter the key is for
	credentialKey := "credentialKey_example" // string | The key's name within the adapter

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RemovePartnerAdapterConnection(context.Background(), partnerId, adapterId, credentialKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RemovePartnerAdapterConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerAdapterConnection`: AdapterConnectionRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RemovePartnerAdapterConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner that keeps the key | 
**adapterId** | **string** | The adapter the key is for | 
**credentialKey** | **string** | The key&#39;s name within the adapter | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemovePartnerAdapterConnectionRequest struct via the builder pattern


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


## RemovePartnerDataDatabase

> PartnerDataDatabaseRemovalResponse RemovePartnerDataDatabase(ctx, partnerId).Execute()

Stop keeping the data of a partner's compositions in its own database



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose database to remove

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RemovePartnerDataDatabase(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RemovePartnerDataDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerDataDatabase`: PartnerDataDatabaseRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RemovePartnerDataDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose database to remove | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemovePartnerDataDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerDataDatabaseRemovalResponse**](PartnerDataDatabaseRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePartnerDemoContent

> RemovePartnerDemoContent200Response RemovePartnerDemoContent(ctx, partnerId, itemId).Execute()

Remove an item from the demo content of a partner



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose demo content to remove from
	itemId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The item to remove

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RemovePartnerDemoContent(context.Background(), partnerId, itemId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RemovePartnerDemoContent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerDemoContent`: RemovePartnerDemoContent200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RemovePartnerDemoContent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose demo content to remove from | 
**itemId** | **string** | The item to remove | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemovePartnerDemoContentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**RemovePartnerDemoContent200Response**](RemovePartnerDemoContent200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePartnerPreset

> PartnerPresetRemovalResponse RemovePartnerPreset(ctx, partnerId, key).Execute()

Take a widget off the partner's presets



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose preset to remove
	key := "key_example" // string | The key of the preset to remove

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RemovePartnerPreset(context.Background(), partnerId, key).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RemovePartnerPreset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerPreset`: PartnerPresetRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RemovePartnerPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose preset to remove | 
**key** | **string** | The key of the preset to remove | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemovePartnerPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**PartnerPresetRemovalResponse**](PartnerPresetRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePartnerStorageDestination

> PartnerStorageRemovalResponse RemovePartnerStorageDestination(ctx, partnerId).Execute()

Stop storing a partner's uploaded files in its own bucket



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose storage destination to remove

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RemovePartnerStorageDestination(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RemovePartnerStorageDestination``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerStorageDestination`: PartnerStorageRemovalResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RemovePartnerStorageDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose storage destination to remove | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemovePartnerStorageDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerStorageRemovalResponse**](PartnerStorageRemovalResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RemovePartnerWorkflowPreset

> RemovePartnerWorkflowPreset200Response RemovePartnerWorkflowPreset(ctx, partnerId, key).Execute()

Stop offering a workflow as a place to start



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose starting point to remove
	key := "key_example" // string | The key of the starting point to remove

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RemovePartnerWorkflowPreset(context.Background(), partnerId, key).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RemovePartnerWorkflowPreset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RemovePartnerWorkflowPreset`: RemovePartnerWorkflowPreset200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RemovePartnerWorkflowPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose starting point to remove | 
**key** | **string** | The key of the starting point to remove | 

### Other Parameters

Other parameters are passed through a pointer to a apiRemovePartnerWorkflowPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**RemovePartnerWorkflowPreset200Response**](RemovePartnerWorkflowPreset200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ReplayPartnerNotificationDelivery

> PartnerNotificationDeliveryResponse ReplayPartnerNotificationDelivery(ctx, partnerId, deliveryId).IdempotencyKey(idempotencyKey).Execute()

Send a webhook delivery again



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose delivery to replay
	deliveryId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The delivery to send again (must be a webhook delivery of this partner)
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.ReplayPartnerNotificationDelivery(context.Background(), partnerId, deliveryId).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.ReplayPartnerNotificationDelivery``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ReplayPartnerNotificationDelivery`: PartnerNotificationDeliveryResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.ReplayPartnerNotificationDelivery`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose delivery to replay | 
**deliveryId** | **string** | The delivery to send again (must be a webhook delivery of this partner) | 

### Other Parameters

Other parameters are passed through a pointer to a apiReplayPartnerNotificationDeliveryRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 

### Return type

[**PartnerNotificationDeliveryResponse**](PartnerNotificationDeliveryResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RotatePartnerEntryContextSecret

> PartnerEntryContextSecretResponse RotatePartnerEntryContextSecret(ctx, partnerId).IdempotencyKey(idempotencyKey).Execute()

Make a secret to sign the context of your embeds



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose secret to make
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RotatePartnerEntryContextSecret(context.Background(), partnerId).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RotatePartnerEntryContextSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RotatePartnerEntryContextSecret`: PartnerEntryContextSecretResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RotatePartnerEntryContextSecret`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose secret to make | 

### Other Parameters

Other parameters are passed through a pointer to a apiRotatePartnerEntryContextSecretRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 

### Return type

[**PartnerEntryContextSecretResponse**](PartnerEntryContextSecretResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## RotatePartnerWebhookSecret

> PartnerNotificationSettingsChangeResponse RotatePartnerWebhookSecret(ctx, partnerId).IdempotencyKey(idempotencyKey).Execute()

Make a new secret for your webhook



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose webhook secret to replace
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.RotatePartnerWebhookSecret(context.Background(), partnerId).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.RotatePartnerWebhookSecret``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `RotatePartnerWebhookSecret`: PartnerNotificationSettingsChangeResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.RotatePartnerWebhookSecret`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose webhook secret to replace | 

### Other Parameters

Other parameters are passed through a pointer to a apiRotatePartnerWebhookSecretRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 

### Return type

[**PartnerNotificationSettingsChangeResponse**](PartnerNotificationSettingsChangeResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SendPartnerNotificationTestEvent

> PartnerNotificationTestEventResultResponse SendPartnerNotificationTestEvent(ctx, partnerId).IdempotencyKey(idempotencyKey).PartnerNotificationTestEventRequest(partnerNotificationTestEventRequest).Execute()

Send a test event to your webhook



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose webhook to try
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Required: a call without it is refused with `400`. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`).
	partnerNotificationTestEventRequest := *openapiclient.NewPartnerNotificationTestEventRequest(openapiclient.PartnerNotificationEventType("invoice.issued")) // PartnerNotificationTestEventRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SendPartnerNotificationTestEvent(context.Background(), partnerId).IdempotencyKey(idempotencyKey).PartnerNotificationTestEventRequest(partnerNotificationTestEventRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SendPartnerNotificationTestEvent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SendPartnerNotificationTestEvent`: PartnerNotificationTestEventResultResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SendPartnerNotificationTestEvent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose webhook to try | 

### Other Parameters

Other parameters are passed through a pointer to a apiSendPartnerNotificationTestEventRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **idempotencyKey** | **string** | Required: a call without it is refused with &#x60;400&#x60;. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 
 **partnerNotificationTestEventRequest** | [**PartnerNotificationTestEventRequest**](PartnerNotificationTestEventRequest.md) |  | 

### Return type

[**PartnerNotificationTestEventResultResponse**](PartnerNotificationTestEventResultResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPartnerAdapterConnection

> AdapterConnectionResponse SetPartnerAdapterConnection(ctx, partnerId, adapterId, credentialKey).SetAdapterConnectionRequest(setAdapterConnectionRequest).Execute()

Connect an adapter key to a partner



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner that keeps the key
	adapterId := "adapterId_example" // string | The adapter the key is for
	credentialKey := "credentialKey_example" // string | The key's name within the adapter
	setAdapterConnectionRequest := *openapiclient.NewSetAdapterConnectionRequest("YOUR_PROVIDER_KEY") // SetAdapterConnectionRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SetPartnerAdapterConnection(context.Background(), partnerId, adapterId, credentialKey).SetAdapterConnectionRequest(setAdapterConnectionRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SetPartnerAdapterConnection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerAdapterConnection`: AdapterConnectionResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SetPartnerAdapterConnection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner that keeps the key | 
**adapterId** | **string** | The adapter the key is for | 
**credentialKey** | **string** | The key&#39;s name within the adapter | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPartnerAdapterConnectionRequest struct via the builder pattern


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


## SetPartnerDataDatabase

> PartnerDataDatabaseResponse SetPartnerDataDatabase(ctx, partnerId).SetPartnerDataDatabaseRequest(setPartnerDataDatabaseRequest).Execute()

Keep the data of a partner's compositions in a Neon database of its own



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose database to set
	setPartnerDataDatabaseRequest := *openapiclient.NewSetPartnerDataDatabaseRequest("postgresql://widgetic_data:YOUR_PASSWORD@ep-cool-name-123456.eu-central-1.aws.neon.tech/neondb") // SetPartnerDataDatabaseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SetPartnerDataDatabase(context.Background(), partnerId).SetPartnerDataDatabaseRequest(setPartnerDataDatabaseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SetPartnerDataDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerDataDatabase`: PartnerDataDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SetPartnerDataDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose database to set | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPartnerDataDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **setPartnerDataDatabaseRequest** | [**SetPartnerDataDatabaseRequest**](SetPartnerDataDatabaseRequest.md) |  | 

### Return type

[**PartnerDataDatabaseResponse**](PartnerDataDatabaseResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPartnerDesignDefaults

> DesignDefaultsResponse SetPartnerDesignDefaults(ctx, partnerId).SetPartnerDesignDefaultsRequest(setPartnerDesignDefaultsRequest).Execute()

Set or clear partner-wide design defaults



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | 
	setPartnerDesignDefaultsRequest := *openapiclient.NewSetPartnerDesignDefaultsRequest(map[string]interface{}(123)) // SetPartnerDesignDefaultsRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SetPartnerDesignDefaults(context.Background(), partnerId).SetPartnerDesignDefaultsRequest(setPartnerDesignDefaultsRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SetPartnerDesignDefaults``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerDesignDefaults`: DesignDefaultsResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SetPartnerDesignDefaults`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** |  | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPartnerDesignDefaultsRequest struct via the builder pattern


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


## SetPartnerPreset

> PartnerPresetResponse SetPartnerPreset(ctx, partnerId, key).SetPartnerPresetRequest(setPartnerPresetRequest).Execute()

Make a widget a preset, or replace a preset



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose preset to set
	key := "key_example" // string | The name your code uses for the preset
	setPartnerPresetRequest := *openapiclient.NewSetPartnerPresetRequest("WidgetId_example") // SetPartnerPresetRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SetPartnerPreset(context.Background(), partnerId, key).SetPartnerPresetRequest(setPartnerPresetRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SetPartnerPreset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerPreset`: PartnerPresetResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SetPartnerPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose preset to set | 
**key** | **string** | The name your code uses for the preset | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPartnerPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **setPartnerPresetRequest** | [**SetPartnerPresetRequest**](SetPartnerPresetRequest.md) |  | 

### Return type

[**PartnerPresetResponse**](PartnerPresetResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPartnerStorageDestination

> PartnerStorageDestinationResponse SetPartnerStorageDestination(ctx, partnerId).SetPartnerStorageDestinationRequest(setPartnerStorageDestinationRequest).Execute()

Set where a partner's uploaded files are stored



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose storage destination to set
	setPartnerStorageDestinationRequest := *openapiclient.NewSetPartnerStorageDestinationRequest("https://abc123.r2.cloudflarestorage.com", "auto", "acme-widget-media", "https://media.example.com", "AccessKeyId_example", "SecretAccessKey_example") // SetPartnerStorageDestinationRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SetPartnerStorageDestination(context.Background(), partnerId).SetPartnerStorageDestinationRequest(setPartnerStorageDestinationRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SetPartnerStorageDestination``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerStorageDestination`: PartnerStorageDestinationResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SetPartnerStorageDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose storage destination to set | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPartnerStorageDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **setPartnerStorageDestinationRequest** | [**SetPartnerStorageDestinationRequest**](SetPartnerStorageDestinationRequest.md) |  | 

### Return type

[**PartnerStorageDestinationResponse**](PartnerStorageDestinationResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SetPartnerWorkflowPreset

> SetPartnerWorkflowPreset200Response SetPartnerWorkflowPreset(ctx, partnerId, key).OfferWorkflowPresetRequest(offerWorkflowPresetRequest).Execute()

Offer a workflow as a place to start, or replace what a key offers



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose starting point to set
	key := "key_example" // string | The name your code and the picker use for the starting point
	offerWorkflowPresetRequest := *openapiclient.NewOfferWorkflowPresetRequest("WorkflowId_example") // OfferWorkflowPresetRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.SetPartnerWorkflowPreset(context.Background(), partnerId, key).OfferWorkflowPresetRequest(offerWorkflowPresetRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.SetPartnerWorkflowPreset``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SetPartnerWorkflowPreset`: SetPartnerWorkflowPreset200Response
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.SetPartnerWorkflowPreset`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose starting point to set | 
**key** | **string** | The name your code and the picker use for the starting point | 

### Other Parameters

Other parameters are passed through a pointer to a apiSetPartnerWorkflowPresetRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **offerWorkflowPresetRequest** | [**OfferWorkflowPresetRequest**](OfferWorkflowPresetRequest.md) |  | 

### Return type

[**SetPartnerWorkflowPreset200Response**](SetPartnerWorkflowPreset200Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePartnerDemoContent

> PartnerDemoItemResponse UpdatePartnerDemoContent(ctx, partnerId, itemId).UpdatePartnerDemoContentRequest(updatePartnerDemoContentRequest).Execute()

Change an item of the demo content of a partner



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose demo content to change
	itemId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The item to change
	updatePartnerDemoContentRequest := *openapiclient.NewUpdatePartnerDemoContentRequest() // UpdatePartnerDemoContentRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.UpdatePartnerDemoContent(context.Background(), partnerId, itemId).UpdatePartnerDemoContentRequest(updatePartnerDemoContentRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.UpdatePartnerDemoContent``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePartnerDemoContent`: PartnerDemoItemResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.UpdatePartnerDemoContent`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose demo content to change | 
**itemId** | **string** | The item to change | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePartnerDemoContentRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **updatePartnerDemoContentRequest** | [**UpdatePartnerDemoContentRequest**](UpdatePartnerDemoContentRequest.md) |  | 

### Return type

[**PartnerDemoItemResponse**](PartnerDemoItemResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePartnerEntryContextSigning

> PartnerEntryContextSigningResponse UpdatePartnerEntryContextSigning(ctx, partnerId).UpdatePartnerEntryContextSigningRequest(updatePartnerEntryContextSigningRequest).IdempotencyKey(idempotencyKey).Execute()

Require a signed context, or stop requiring it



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose context signing to change
	updatePartnerEntryContextSigningRequest := *openapiclient.NewUpdatePartnerEntryContextSigningRequest(false) // UpdatePartnerEntryContextSigningRequest | 
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Optional: without it the call is carried out every time it is sent. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`). (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.UpdatePartnerEntryContextSigning(context.Background(), partnerId).UpdatePartnerEntryContextSigningRequest(updatePartnerEntryContextSigningRequest).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.UpdatePartnerEntryContextSigning``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePartnerEntryContextSigning`: PartnerEntryContextSigningResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.UpdatePartnerEntryContextSigning`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose context signing to change | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePartnerEntryContextSigningRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePartnerEntryContextSigningRequest** | [**UpdatePartnerEntryContextSigningRequest**](UpdatePartnerEntryContextSigningRequest.md) |  | 
 **idempotencyKey** | **string** | Optional: without it the call is carried out every time it is sent. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 

### Return type

[**PartnerEntryContextSigningResponse**](PartnerEntryContextSigningResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdatePartnerNotificationSettings

> PartnerNotificationSettingsChangeResponse UpdatePartnerNotificationSettings(ctx, partnerId).UpdatePartnerNotificationSettingsRequest(updatePartnerNotificationSettingsRequest).IdempotencyKey(idempotencyKey).Execute()

Choose where your notifications go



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose notification settings to change
	updatePartnerNotificationSettingsRequest := *openapiclient.NewUpdatePartnerNotificationSettingsRequest() // UpdatePartnerNotificationSettingsRequest | 
	idempotencyKey := "9b2d6f0a-3c41-4e5a-8d77-1f2e3a4b5c6d" // string | Optional: without it the call is carried out every time it is sent. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, `-` and `_`. Send the same key again when you retry (after a timeout, a dropped connection or a `5xx`) and the call is carried out once: the retry gets the first answer back, marked `X-Idempotency-Cached: true`. The same key with a different body is refused with `422`, and a retry that arrives while the first call is still running with `409` (see `Retry-After`). (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.UpdatePartnerNotificationSettings(context.Background(), partnerId).UpdatePartnerNotificationSettingsRequest(updatePartnerNotificationSettingsRequest).IdempotencyKey(idempotencyKey).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.UpdatePartnerNotificationSettings``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdatePartnerNotificationSettings`: PartnerNotificationSettingsChangeResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.UpdatePartnerNotificationSettings`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose notification settings to change | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdatePartnerNotificationSettingsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updatePartnerNotificationSettingsRequest** | [**UpdatePartnerNotificationSettingsRequest**](UpdatePartnerNotificationSettingsRequest.md) |  | 
 **idempotencyKey** | **string** | Optional: without it the call is carried out every time it is sent. A key of your own that names this one request; a UUID is ideal. It is 8 to 50 characters of letters, digits, &#x60;-&#x60; and &#x60;_&#x60;. Send the same key again when you retry (after a timeout, a dropped connection or a &#x60;5xx&#x60;) and the call is carried out once: the retry gets the first answer back, marked &#x60;X-Idempotency-Cached: true&#x60;. The same key with a different body is refused with &#x60;422&#x60;, and a retry that arrives while the first call is still running with &#x60;409&#x60; (see &#x60;Retry-After&#x60;). | 

### Return type

[**PartnerNotificationSettingsChangeResponse**](PartnerNotificationSettingsChangeResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## VerifyPartnerDataDatabase

> PartnerDataDatabaseResponse VerifyPartnerDataDatabase(ctx, partnerId).Execute()

Check that a partner's own database still works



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose database to check

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.VerifyPartnerDataDatabase(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.VerifyPartnerDataDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `VerifyPartnerDataDatabase`: PartnerDataDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.VerifyPartnerDataDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose database to check | 

### Other Parameters

Other parameters are passed through a pointer to a apiVerifyPartnerDataDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerDataDatabaseResponse**](PartnerDataDatabaseResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## VerifyPartnerStorageDestination

> PartnerStorageDestinationResponse VerifyPartnerStorageDestination(ctx, partnerId).Execute()

Check that a partner's storage destination still works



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
	partnerId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The partner whose storage destination to check

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PartnersAPI.VerifyPartnerStorageDestination(context.Background(), partnerId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PartnersAPI.VerifyPartnerStorageDestination``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `VerifyPartnerStorageDestination`: PartnerStorageDestinationResponse
	fmt.Fprintf(os.Stdout, "Response from `PartnersAPI.VerifyPartnerStorageDestination`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**partnerId** | **string** | The partner whose storage destination to check | 

### Other Parameters

Other parameters are passed through a pointer to a apiVerifyPartnerStorageDestinationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**PartnerStorageDestinationResponse**](PartnerStorageDestinationResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

