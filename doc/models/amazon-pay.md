
# Amazon Pay

## Structure

`AmazonPay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AmazonPayToken` | `String` | Optional | This is the `amazonPayToken` that you obtained from the [Get Checkout Session](https://amazon-pay-acquirer-guide.s3-eu-west-1.amazonaws.com/v1/amazon-pay-api-v2/checkout-session.html#get-checkout-session) response. This token is used for API only integration specifically. | String getAmazonPayToken() | setAmazonPayToken(String amazonPayToken) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `CheckoutSessionId` | `String` | Optional | The `checkoutSessionId` is used to identify the checkout session at the Amazon Pay side. This field is required only for drop-in and components integration, where it replaces the amazonPayToken. | String getCheckoutSessionId() | setCheckoutSessionId(String checkoutSessionId) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type3`](../../doc/models/type-3.md) | Optional | **amazonpay**<br><br>**Default**: `Type3.AMAZONPAY` | Type3 getType() | setType(Type3 type) |

## Example (as JSON)

```json
{
  "type": "amazonpay",
  "amazonPayToken": "amazonPayToken4",
  "checkoutAttemptId": "checkoutAttemptId2",
  "checkoutSessionId": "checkoutSessionId4",
  "sdkData": "sdkData4"
}
```

