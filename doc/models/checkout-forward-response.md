
# Checkout Forward Response

## Structure

`CheckoutForwardResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantReference` | `String` | Optional | Merchant defined payment reference. | String getMerchantReference() | setMerchantReference(String merchantReference) |
| `PspReference` | `String` | Optional | Adyen's 16-character reference associated with the transaction/request. This value is globally unique. Use this reference when you communicate with us about this request. | String getPspReference() | setPspReference(String pspReference) |
| `Response` | [`CheckoutForwardResponseFromUrl2`](../../doc/models/checkout-forward-response-from-url-2.md) | Required | The details of the response Adyen received from the third party. | CheckoutForwardResponseFromUrl2 getResponse() | setResponse(CheckoutForwardResponseFromUrl2 response) |
| `StoredPaymentMethodId` | `String` | Optional | The unique identifier of the token. | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |

## Example (as JSON)

```json
{
  "merchantReference": "merchantReference4",
  "pspReference": "pspReference6",
  "response": {
    "body": "body6",
    "headers": {
      "key0": "headers3",
      "key1": "headers4",
      "key2": "headers5"
    },
    "status": 110
  },
  "storedPaymentMethodId": "storedPaymentMethodId6"
}
```

