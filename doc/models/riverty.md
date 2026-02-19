
# Riverty

*This model accepts additional fields of type Object.*

## Structure

`Riverty`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingAddress` | `String` | Optional | The address where to send the invoice. | String getBillingAddress() | setBillingAddress(String billingAddress) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `DeliveryAddress` | `String` | Optional | The address where the goods should be delivered. | String getDeliveryAddress() | setDeliveryAddress(String deliveryAddress) |
| `DeviceFingerprint` | `String` | Optional | A string containing the shopper's device fingerprint. For more information, refer to [Device fingerprinting](https://docs.adyen.com/risk-management/device-fingerprinting).<br><br>**Constraints**: *Maximum Length*: `5000` | String getDeviceFingerprint() | setDeviceFingerprint(String deviceFingerprint) |
| `Iban` | `String` | Optional | The iban number of the customer<br><br>**Constraints**: *Maximum Length*: `34` | String getIban() | setIban(String iban) |
| `PersonalDetails` | `String` | Optional | Shopper name, date of birth, phone number, and email address. | String getPersonalDetails() | setPersonalDetails(String personalDetails) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Subtype` | `String` | Optional | The payment method subtype. | String getSubtype() | setSubtype(String subtype) |
| `Type` | [`Type43`](../../doc/models/type-43.md) | Required | **riverty**<br><br>**Default**: `Type43.RIVERTY` | Type43 getType() | setType(Type43 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "riverty",
  "billingAddress": "billingAddress2",
  "checkoutAttemptId": "checkoutAttemptId0",
  "deliveryAddress": "deliveryAddress0",
  "deviceFingerprint": "deviceFingerprint0",
  "iban": "iban8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

