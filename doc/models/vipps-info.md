
# Vipps Info

## Structure

`VippsInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Logo` | `String` | Required | Vipps logo. Format: Base64-encoded string. | String getLogo() | setLogo(String logo) |
| `SubscriptionCancelUrl` | `String` | Optional | Vipps subscription cancel url (required in case of [recurring payments](https://docs.adyen.com/online-payments/tokenization)) | String getSubscriptionCancelUrl() | setSubscriptionCancelUrl(String subscriptionCancelUrl) |

## Example (as JSON)

```json
{
  "logo": "logo8",
  "subscriptionCancelUrl": "subscriptionCancelUrl0"
}
```

