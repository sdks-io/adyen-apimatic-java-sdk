
# Create Order Response

## Structure

`CreateOrderResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AdditionalData` | `Map<String, String>` | Optional | Contains additional information about the payment. Some data fields are included only if you select them first: Go to **Customer Area** > **Developers** > **Additional data**. | Map<String, String> getAdditionalData() | setAdditionalData(Map<String, String> additionalData) |
| `Amount` | [`Amount11`](../../doc/models/amount-11.md) | Required | The initial amount of the order. | Amount11 getAmount() | setAmount(Amount11 amount) |
| `ExpiresAt` | `String` | Required | The date that the order will expire. | String getExpiresAt() | setExpiresAt(String expiresAt) |
| `FraudResult` | [`FraudResult1`](../../doc/models/fraud-result-1.md) | Optional | The fraud result properties of the payment. | FraudResult1 getFraudResult() | setFraudResult(FraudResult1 fraudResult) |
| `OrderData` | `String` | Required | The encrypted data that will be used by merchant for adding payments to the order. | String getOrderData() | setOrderData(String orderData) |
| `PspReference` | `String` | Optional | Adyen's 16-character reference associated with the transaction/request. This value is globally unique; quote it when communicating with us about this request. | String getPspReference() | setPspReference(String pspReference) |
| `Reference` | `String` | Optional | The reference provided by merchant for creating the order. | String getReference() | setReference(String reference) |
| `RefusalReason` | `String` | Optional | If the payment's authorisation is refused or an error occurs during authorisation, this field holds Adyen's mapped reason for the refusal or a description of the error. When a transaction fails, the authorisation response includes `resultCode` and `refusalReason` values.<br><br>For more information, see [Refusal reasons](https://docs.adyen.com/development-resources/refusal-reasons). | String getRefusalReason() | setRefusalReason(String refusalReason) |
| `RemainingAmount` | [`Amount22`](../../doc/models/amount-22.md) | Required | The remaining amount in the order. | Amount22 getRemainingAmount() | setRemainingAmount(Amount22 remainingAmount) |
| `ResultCode` | `String` | Required, Constant | The result of the order creation request.<br>The value is always **Success**.<br><br>**Value**: `"Success"` | String getResultCode() | setResultCode(String resultCode) |

## Example (as JSON)

```json
{
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "expiresAt": "expiresAt4",
  "orderData": "orderData0",
  "remainingAmount": {
    "currency": "currency6",
    "value": 156
  },
  "resultCode": "Success",
  "additionalData": {
    "key0": "additionalData8",
    "key1": "additionalData9"
  },
  "fraudResult": {
    "accountScore": 232,
    "results": [
      {
        "accountScore": 102,
        "checkId": 246,
        "name": "name6"
      },
      {
        "accountScore": 102,
        "checkId": 246,
        "name": "name6"
      }
    ]
  },
  "pspReference": "pspReference0",
  "reference": "reference6",
  "refusalReason": "refusalReason8"
}
```

