
# Create Order Request

## Structure

`CreateOrderRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Amount` | [`Amount20`](../../doc/models/amount-20.md) | Required | The total amount of the order. | Amount20 getAmount() | setAmount(Amount20 amount) |
| `ExpiresAt` | `String` | Optional | The date when the order should expire. If not provided, the default expiry duration is 1 day.<br><br>[ISO 8601](https://www.w3.org/TR/NOTE-datetime) format: YYYY-MM-DDThh:mm:ss+TZD, for example, **2020-12-18T10:15:30+01:00**. | String getExpiresAt() | setExpiresAt(String expiresAt) |
| `MerchantAccount` | `String` | Required | The merchant account identifier, with which you want to process the order. | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |
| `Reference` | `String` | Required | A custom reference identifying the order. | String getReference() | setReference(String reference) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "expiresAt": "expiresAt4",
  "merchantAccount": "merchantAccount0",
  "reference": "reference4"
}
```

