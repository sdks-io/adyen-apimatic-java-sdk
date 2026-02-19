
# Merchant Links 2

References to resources connected with this merchant.

## Structure

`MerchantLinks2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ApiCredentials` | [`LinksElement`](../../doc/models/links-element.md) | Optional | - | LinksElement getApiCredentials() | setApiCredentials(LinksElement apiCredentials) |
| `Self` | [`LinksElement6`](../../doc/models/links-element-6.md) | Required | Link to the resource itself. | LinksElement6 getSelf() | setSelf(LinksElement6 self) |
| `Users` | [`LinksElement`](../../doc/models/links-element.md) | Optional | - | LinksElement getUsers() | setUsers(LinksElement users) |
| `Webhooks` | [`LinksElement`](../../doc/models/links-element.md) | Optional | - | LinksElement getWebhooks() | setWebhooks(LinksElement webhooks) |

## Example (as JSON)

```json
{
  "apiCredentials": {
    "href": "href8"
  },
  "self": {
    "href": "href0"
  },
  "users": {
    "href": "href8"
  },
  "webhooks": {
    "href": "href8"
  }
}
```

