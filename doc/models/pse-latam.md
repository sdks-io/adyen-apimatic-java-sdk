
# Pse Latam

*This model accepts additional fields of type Object.*

## Structure

`PseLatam`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Bank` | `String` | Required | The shopper's bank. | String getBank() | setBank(String bank) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `ClientType` | `String` | Required | The client type. | String getClientType() | setClientType(String clientType) |
| `Identification` | `String` | Required | The identification code. | String getIdentification() | setIdentification(String identification) |
| `IdentificationType` | `String` | Required | The identification type. | String getIdentificationType() | setIdentificationType(String identificationType) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `Type` | [`Type40`](../../doc/models/type-40.md) | Optional | The payment method type. | Type40 getType() | setType(Type40 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "bank": "bank4",
  "checkoutAttemptId": "checkoutAttemptId2",
  "clientType": "clientType4",
  "identification": "identification4",
  "identificationType": "identificationType8",
  "sdkData": "sdkData4",
  "type": "pse_payulatam",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

