
# Checkout Qr Code Action

## Structure

`CheckoutQrCodeAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ExpiresAt` | `String` | Optional | Expiry time of the QR code. | String getExpiresAt() | setExpiresAt(String expiresAt) |
| `PaymentData` | `String` | Optional | Encoded payment data. | String getPaymentData() | setPaymentData(String paymentData) |
| `PaymentMethodType` | `String` | Optional | Specifies the payment method. | String getPaymentMethodType() | setPaymentMethodType(String paymentMethodType) |
| `QrCodeData` | `String` | Optional | The contents of the QR code as a UTF8 string. | String getQrCodeData() | setQrCodeData(String qrCodeData) |
| `Type` | `String` | Required, Constant | **qrCode**<br><br>**Value**: `"qrCode"` | String getType() | setType(String type) |
| `Url` | `String` | Optional | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "type": "qrCode",
  "expiresAt": "expiresAt8",
  "paymentData": "paymentData4",
  "paymentMethodType": "paymentMethodType4",
  "qrCodeData": "qrCodeData4",
  "url": "url6"
}
```

