
# Checkout Sdk Action

## Structure

`CheckoutSdkAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentData` | `String` | Optional | Encoded payment data. | String getPaymentData() | setPaymentData(String paymentData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `SdkData` | `Map<String, String>` | Optional | The data to pass to the SDK. | Map<String, String> getSdkData() | setSdkData(Map<String, String> sdkData) |
| `Type` | [`Type17`](../../doc/models/type-17.md) | Required | The type of the action. | Type17 getType() | setType(Type17 type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "paymentData": "paymentData4",
  "paymentMethodType": "paymentMethodType4",
  "sdkData": {
    "key0": "sdkData3",
    "key1": "sdkData4"
  },
  "type": "sdk",
  "url": "url6"
}
```

