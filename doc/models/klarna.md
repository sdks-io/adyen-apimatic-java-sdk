
# Klarna

## Structure

`Klarna`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingAddress` | `String` | Optional | The address where to send the invoice. | String getBillingAddress() | setBillingAddress(String billingAddress) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `DeliveryAddress` | `String` | Optional | The address where the goods should be delivered. | String getDeliveryAddress() | setDeliveryAddress(String deliveryAddress) |
| `PersonalDetails` | `String` | Optional | Shopper name, date of birth, phone number, and email address. | String getPersonalDetails() | setPersonalDetails(String personalDetails) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Subtype` | `String` | Optional | The type of flow to initiate. | String getSubtype() | setSubtype(String subtype) |
| `Type` | [`Type29`](../../doc/models/type-29.md) | Required | **klarna**<br><br>**Default**: `Type29.KLARNA` | Type29 getType() | setType(Type29 type) |

## Example (as JSON)

```json
{
  "type": "klarna",
  "billingAddress": "billingAddress8",
  "checkoutAttemptId": "checkoutAttemptId6",
  "deliveryAddress": "deliveryAddress6",
  "personalDetails": "personalDetails8",
  "recurringDetailReference": "recurringDetailReference0"
}
```

