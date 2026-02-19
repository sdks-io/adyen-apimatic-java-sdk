
# Webhook Links 2

References to resources connected with this webhook.

## Structure

`WebhookLinks2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Company` | [`LinksElement15`](../../doc/models/links-element-15.md) | Optional | The company account that the webhook is configured for. Only present for company-level webhooks. | LinksElement15 getCompany() | setCompany(LinksElement15 company) |
| `GenerateHmac` | [`LinksElement16`](../../doc/models/links-element-16.md) | Required | Generate an HMAC key. | LinksElement16 getGenerateHmac() | setGenerateHmac(LinksElement16 generateHmac) |
| `Merchant` | [`LinksElement17`](../../doc/models/links-element-17.md) | Optional | The merchant account that the webhook is configured for. Only present for merchant-level webhooks. | LinksElement17 getMerchant() | setMerchant(LinksElement17 merchant) |
| `Self` | [`LinksElement6`](../../doc/models/links-element-6.md) | Required | Link to the resource itself. | LinksElement6 getSelf() | setSelf(LinksElement6 self) |
| `TestWebhook` | [`LinksElement19`](../../doc/models/links-element-19.md) | Required | Test the webhook setup. | LinksElement19 getTestWebhook() | setTestWebhook(LinksElement19 testWebhook) |

## Example (as JSON)

```json
{
  "company": {
    "href": "href2"
  },
  "generateHmac": {
    "href": "href6"
  },
  "merchant": {
    "href": "href6"
  },
  "self": {
    "href": "href0"
  },
  "testWebhook": {
    "href": "href6"
  }
}
```

