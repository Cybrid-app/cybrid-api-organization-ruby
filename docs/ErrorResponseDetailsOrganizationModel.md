# CybridApiOrganization::ErrorResponseDetailsOrganizationModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **allowed_values** | **Array&lt;String&gt;** | The values accepted, any one of which is enough. Optional when message_code is invalid_subject. | [optional] |
| **resource_guid** | **String** | The guid of the existing resource. Optional when message_code is idempotency_key_not_replayable. | [optional] |

## Example

```ruby
require 'cybrid_api_organization_ruby'

instance = CybridApiOrganization::ErrorResponseDetailsOrganizationModel.new(
  allowed_values: null,
  resource_guid: null
)
```

