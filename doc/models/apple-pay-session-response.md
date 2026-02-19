
# Apple Pay Session Response

## Structure

`ApplePaySessionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `String` | Required | Base64 encoded data you need to [complete the Apple Pay merchant validation](https://docs.adyen.com/payment-methods/apple-pay/api-only?tab=adyen-certificate-validation_1#complete-apple-pay-session-validation). | String getData() | setData(String data) |

## Example (as JSON)

```json
{
  "data": "data4"
}
```

