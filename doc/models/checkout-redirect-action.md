
# Checkout Redirect Action

## Structure

`CheckoutRedirectAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `Map<String, String>` | Optional | When the redirect URL must be accessed via POST, use this data to post to the redirect URL. | Map<String, String> getData() | setData(Map<String, String> data) |
| `Method` | `String` | Optional | Specifies the HTTP method, for example GET or POST. | String getMethod() | setMethod(String method) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `Type` | `String` | Required, Constant | **redirect**<br><br>**Value**: `"redirect"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "redirect",
  "data": {
    "key0": "data5",
    "key1": "data6",
    "key2": "data7"
  },
  "method": "method4",
  "paymentMethodType": "paymentMethodType2",
  "url": "url4"
}
```

