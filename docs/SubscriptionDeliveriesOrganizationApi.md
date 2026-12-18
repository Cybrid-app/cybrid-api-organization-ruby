# CybridApiOrganization::SubscriptionDeliveriesOrganizationApi

All URIs are relative to *https://organization.sandbox.cybrid.app*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_subscription_delivery**](SubscriptionDeliveriesOrganizationApi.md#create_subscription_delivery) | **POST** /api/subscription_deliveries | Create SubscriptionDelivery |
| [**get_subscription_delivery**](SubscriptionDeliveriesOrganizationApi.md#get_subscription_delivery) | **GET** /api/subscription_deliveries/{subscription_delivery_guid} | Get Subscription Delivery  |
| [**list_subscription_deliveries**](SubscriptionDeliveriesOrganizationApi.md#list_subscription_deliveries) | **GET** /api/subscription_deliveries | Get subscription deliveries list |


## create_subscription_delivery

> <SubscriptionDeliveryOrganizationModel> create_subscription_delivery(post_subscription_delivery_organization_model, opts)

Create SubscriptionDelivery

Creates a SubscriptionDelivery.  ## Subscription Delivery  Create a SubscriptionDelivery to retry the delivery of a SubscriptionEvent to a Subscription.  ## State  | State | Description | |-------|-------------| | storing | The Platform is storing the SubscriptionDelivery details in our private store | | completed | The Platform has successfully delivered the SubscriptionEvent to specified Subscription | | failing | The Platform is failing to deliver the SubscriptionDelivery,  a new attempt will be made (see `next_attempt_at`) | | failed | The Platform has failed to deliver the SubscriptionDelivery, no more attempts will be made |  Required scope: **subscription_events:execute**

### Examples

```ruby
require 'time'
require 'cybrid_api_organization_ruby'
# setup authorization
CybridApiOrganization.configure do |config|
  # Configure OAuth2 access token for authorization: oauth2
  config.access_token = 'YOUR ACCESS TOKEN'

  # Configure Bearer authorization (JWT): BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = CybridApiOrganization::SubscriptionDeliveriesOrganizationApi.new
post_subscription_delivery_organization_model = CybridApiOrganization::PostSubscriptionDeliveryOrganizationModel.new({subscription_event_guid: 'subscription_event_guid_example', subscription_guid: 'subscription_guid_example'}) # PostSubscriptionDeliveryOrganizationModel | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | A unique key, such as a UUID, that identifies this request and any retries of it.
}

begin
  # Create SubscriptionDelivery
  result = api_instance.create_subscription_delivery(post_subscription_delivery_organization_model, opts)
  p result
rescue CybridApiOrganization::ApiError => e
  puts "Error when calling SubscriptionDeliveriesOrganizationApi->create_subscription_delivery: #{e}"
end
```

#### Using the create_subscription_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubscriptionDeliveryOrganizationModel>, Integer, Hash)> create_subscription_delivery_with_http_info(post_subscription_delivery_organization_model, opts)

```ruby
begin
  # Create SubscriptionDelivery
  data, status_code, headers = api_instance.create_subscription_delivery_with_http_info(post_subscription_delivery_organization_model, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubscriptionDeliveryOrganizationModel>
rescue CybridApiOrganization::ApiError => e
  puts "Error when calling SubscriptionDeliveriesOrganizationApi->create_subscription_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **post_subscription_delivery_organization_model** | [**PostSubscriptionDeliveryOrganizationModel**](PostSubscriptionDeliveryOrganizationModel.md) |  |  |
| **idempotency_key** | **String** | A unique key, such as a UUID, that identifies this request and any retries of it. | [optional] |

### Return type

[**SubscriptionDeliveryOrganizationModel**](SubscriptionDeliveryOrganizationModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_subscription_delivery

> <SubscriptionDeliveryOrganizationModel> get_subscription_delivery(subscription_delivery_guid)

Get Subscription Delivery 

Retrieves a subscription delivery.  Required scope: **subscription_events:read**

### Examples

```ruby
require 'time'
require 'cybrid_api_organization_ruby'
# setup authorization
CybridApiOrganization.configure do |config|
  # Configure OAuth2 access token for authorization: oauth2
  config.access_token = 'YOUR ACCESS TOKEN'

  # Configure Bearer authorization (JWT): BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = CybridApiOrganization::SubscriptionDeliveriesOrganizationApi.new
subscription_delivery_guid = 'subscription_delivery_guid_example' # String | Identifier for the subscription delivery.

begin
  # Get Subscription Delivery 
  result = api_instance.get_subscription_delivery(subscription_delivery_guid)
  p result
rescue CybridApiOrganization::ApiError => e
  puts "Error when calling SubscriptionDeliveriesOrganizationApi->get_subscription_delivery: #{e}"
end
```

#### Using the get_subscription_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubscriptionDeliveryOrganizationModel>, Integer, Hash)> get_subscription_delivery_with_http_info(subscription_delivery_guid)

```ruby
begin
  # Get Subscription Delivery 
  data, status_code, headers = api_instance.get_subscription_delivery_with_http_info(subscription_delivery_guid)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubscriptionDeliveryOrganizationModel>
rescue CybridApiOrganization::ApiError => e
  puts "Error when calling SubscriptionDeliveriesOrganizationApi->get_subscription_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **subscription_delivery_guid** | **String** | Identifier for the subscription delivery. |  |

### Return type

[**SubscriptionDeliveryOrganizationModel**](SubscriptionDeliveryOrganizationModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_subscription_deliveries

> <SubscriptionDeliveryListOrganizationModel> list_subscription_deliveries(opts)

Get subscription deliveries list

Retrieves a listing of subscription deliveries s.  Required scope: **subscription_events:read**

### Examples

```ruby
require 'time'
require 'cybrid_api_organization_ruby'
# setup authorization
CybridApiOrganization.configure do |config|
  # Configure OAuth2 access token for authorization: oauth2
  config.access_token = 'YOUR ACCESS TOKEN'

  # Configure Bearer authorization (JWT): BearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = CybridApiOrganization::SubscriptionDeliveriesOrganizationApi.new
opts = {
  page: 56, # Integer | The page index to retrieve.
  per_page: 56, # Integer | The number of entities per page to return.
  guid: 'guid_example', # String | Comma separated subscription_delivery_guids to list subscription deliveries for.
  subscription_event_guid: 'subscription_event_guid_example', # String | Comma separated subscription_event_guids to list subscription deliveries for.
  subscription_guid: 'subscription_guid_example', # String | Comma separated subscription_guids to list subscription deliveries for.
  state: 'state_example', # String | Comma separated states to list subscription deliveries for.
  event_type: 'event_type_example', # String | Comma separated event types to list subscription deliveries for.
  completed_at_gte: 'completed_at_gte_example', # String | ISO8601 datetime; only deliveries completed at or after this time are returned.
  completed_at_lt: 'completed_at_lt_example' # String | ISO8601 datetime; only deliveries completed before this time are returned.
}

begin
  # Get subscription deliveries list
  result = api_instance.list_subscription_deliveries(opts)
  p result
rescue CybridApiOrganization::ApiError => e
  puts "Error when calling SubscriptionDeliveriesOrganizationApi->list_subscription_deliveries: #{e}"
end
```

#### Using the list_subscription_deliveries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubscriptionDeliveryListOrganizationModel>, Integer, Hash)> list_subscription_deliveries_with_http_info(opts)

```ruby
begin
  # Get subscription deliveries list
  data, status_code, headers = api_instance.list_subscription_deliveries_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubscriptionDeliveryListOrganizationModel>
rescue CybridApiOrganization::ApiError => e
  puts "Error when calling SubscriptionDeliveriesOrganizationApi->list_subscription_deliveries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **page** | **Integer** | The page index to retrieve. | [optional] |
| **per_page** | **Integer** | The number of entities per page to return. | [optional] |
| **guid** | **String** | Comma separated subscription_delivery_guids to list subscription deliveries for. | [optional] |
| **subscription_event_guid** | **String** | Comma separated subscription_event_guids to list subscription deliveries for. | [optional] |
| **subscription_guid** | **String** | Comma separated subscription_guids to list subscription deliveries for. | [optional] |
| **state** | **String** | Comma separated states to list subscription deliveries for. | [optional] |
| **event_type** | **String** | Comma separated event types to list subscription deliveries for. | [optional] |
| **completed_at_gte** | **String** | ISO8601 datetime; only deliveries completed at or after this time are returned. | [optional] |
| **completed_at_lt** | **String** | ISO8601 datetime; only deliveries completed before this time are returned. | [optional] |

### Return type

[**SubscriptionDeliveryListOrganizationModel**](SubscriptionDeliveryListOrganizationModel.md)

### Authorization

[oauth2](../README.md#oauth2), [BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

