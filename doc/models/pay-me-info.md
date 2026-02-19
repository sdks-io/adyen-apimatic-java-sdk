
# Pay Me Info

## Structure

`PayMeInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DisplayName` | `String` | Required | Merchant display name | String getDisplayName() | setDisplayName(String displayName) |
| `Logo` | `String` | Required | Merchant logo. Format: Base64-encoded string. | String getLogo() | setLogo(String logo) |
| `SupportEmail` | `String` | Required | The email address of merchant support. | String getSupportEmail() | setSupportEmail(String supportEmail) |

## Example (as JSON)

```json
{
  "displayName": "displayName8",
  "logo": "logo0",
  "supportEmail": "supportEmail0"
}
```

