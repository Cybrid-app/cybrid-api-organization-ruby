# CybridApiOrganization::ErrorResponseOrganizationModel

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **Integer** | Status code for Http Request |  |
| **error_message** | **String** | Error message |  |
| **message_code** | **String** | Message code for Error |  |
| **details** | [**ErrorResponseDetailsOrganizationModel**](ErrorResponseDetailsOrganizationModel.md) |  | [optional] |

## Example

```ruby
require 'cybrid_api_organization_ruby'

instance = CybridApiOrganization::ErrorResponseOrganizationModel.new(
  status: null,
  error_message: null,
  message_code: null,
  details: null
)
```

