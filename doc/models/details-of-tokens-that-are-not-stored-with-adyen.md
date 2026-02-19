
# Details of Tokens That Are Not Stored With Adyen

## Structure

`DetailsOfTokensThatAreNotStoredWithAdyen`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `ExpiryMonth` | `String` | Optional | The card expiry month. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional | The card expiry year. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `HolderName` | `String` | Optional | The name of the card holder.<br><br>**Constraints**: *Maximum Length*: `15000` | String getHolderName() | setHolderName(String holderName) |
| `Number` | `String` | Optional | The card number. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getNumber() | setNumber(String number) |
| `StoredPaymentMethodId` | `String` | Required | Identifier used to fetch the token from the external service<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Subtype` | `String` | Required, Constant | The external service from which to fetch the token. Supported only for specific companies. Contact Adyen if you want to use this feature.<br><br>**Value**: `"hilton"` | String getSubtype() | setSubtype(String subtype) |
| `Type` | `String` | Required, Constant | The type of token. Allowed value: **externalToken**.<br><br>**Value**: `"externalToken"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "storedPaymentMethodId": "storedPaymentMethodId8",
  "subtype": "hilton",
  "type": "externalToken",
  "checkoutAttemptId": "checkoutAttemptId0",
  "expiryMonth": "expiryMonth8",
  "expiryYear": "expiryYear8",
  "holderName": "holderName0",
  "number": "number2"
}
```

