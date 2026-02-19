
# Update Merchant Api Credential Request

## Structure

`UpdateMerchantApiCredentialRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Active` | `Boolean` | Optional | Indicates if the API credential is enabled. | Boolean getActive() | setActive(Boolean active) |
| `AllowedOrigins` | `List<String>` | Optional | The new list of [allowed origins](https://docs.adyen.com/development-resources/client-side-authentication#allowed-origins) for the API credential. | List<String> getAllowedOrigins() | setAllowedOrigins(List<String> allowedOrigins) |
| `Description` | `String` | Optional | Description of the API credential. | String getDescription() | setDescription(String description) |
| `Roles` | `List<String>` | Optional | List of [roles](https://docs.adyen.com/development-resources/api-credentials#roles-1) for the API credential. Only roles assigned to 'ws@Company.<CompanyName>' can be assigned to other API credentials. | List<String> getRoles() | setRoles(List<String> roles) |

## Example (as JSON)

```json
{
  "active": false,
  "allowedOrigins": [
    "allowedOrigins0",
    "allowedOrigins1"
  ],
  "description": "description8",
  "roles": [
    "roles4",
    "roles5"
  ]
}
```

