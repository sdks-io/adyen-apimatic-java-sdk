
# Api Credential Links 2

References to resources linked to the API credential.

## Structure

`ApiCredentialLinks2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AllowedOrigins` | [`LinksElement1`](../../doc/models/links-element-1.md) | Optional | List of allowed origins. | LinksElement1 getAllowedOrigins() | setAllowedOrigins(LinksElement1 allowedOrigins) |
| `Company` | [`LinksElement2`](../../doc/models/links-element-2.md) | Optional | Company account that the API credential is linked to. Only present for company-level webhooks. | LinksElement2 getCompany() | setCompany(LinksElement2 company) |
| `GenerateApiKey` | [`LinksElement3`](../../doc/models/links-element-3.md) | Optional | Generates a new API key. When you generate a new one, the existing key remains valid for 24 hours. | LinksElement3 getGenerateApiKey() | setGenerateApiKey(LinksElement3 generateApiKey) |
| `GenerateClientKey` | [`LinksElement4`](../../doc/models/links-element-4.md) | Optional | Generates a new client key, used to authenticate client-side requests. When you generate a new one, the existing key remains valid for 24 hours. | LinksElement4 getGenerateClientKey() | setGenerateClientKey(LinksElement4 generateClientKey) |
| `Merchant` | [`LinksElement5`](../../doc/models/links-element-5.md) | Optional | The merchant account that the API credential is linked to. Only present for merchant-level API credentials. | LinksElement5 getMerchant() | setMerchant(LinksElement5 merchant) |
| `Self` | [`LinksElement6`](../../doc/models/links-element-6.md) | Required | Link to the resource itself. | LinksElement6 getSelf() | setSelf(LinksElement6 self) |

## Example (as JSON)

```json
{
  "allowedOrigins": {
    "href": "href6"
  },
  "company": {
    "href": "href2"
  },
  "generateApiKey": {
    "href": "href6"
  },
  "generateClientKey": {
    "href": "href4"
  },
  "merchant": {
    "href": "href6"
  },
  "self": {
    "href": "href0"
  }
}
```

