
# Payment Method to Store 1

Contains the information required to store a payment method.

## Structure

`PaymentMethodToStore1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Brand` | `String` | Optional | Secondary brand of the card. For example: **plastix**, **hmclub**. | String getBrand() | setBrand(String brand) |
| `Cvc` | `String` | Optional | The card verification code. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getCvc() | setCvc(String cvc) |
| `EncryptedCard` | `String` | Optional | The encrypted card.<br><br>**Constraints**: *Maximum Length*: `40000` | String getEncryptedCard() | setEncryptedCard(String encryptedCard) |
| `EncryptedCardNumber` | `String` | Optional | The encrypted card number.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedCardNumber() | setEncryptedCardNumber(String encryptedCardNumber) |
| `EncryptedExpiryMonth` | `String` | Optional | The encrypted card expiry month.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedExpiryMonth() | setEncryptedExpiryMonth(String encryptedExpiryMonth) |
| `EncryptedExpiryYear` | `String` | Optional | The encrypted card expiry year.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedExpiryYear() | setEncryptedExpiryYear(String encryptedExpiryYear) |
| `EncryptedSecurityCode` | `String` | Optional | The encrypted card verification code.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedSecurityCode() | setEncryptedSecurityCode(String encryptedSecurityCode) |
| `ExpiryMonth` | `String` | Optional | The card expiry month. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional | The card expiry year. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `HolderName` | `String` | Optional | The name of the card holder. | String getHolderName() | setHolderName(String holderName) |
| `Number` | `String` | Optional | The card number. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getNumber() | setNumber(String number) |
| `Type` | `String` | Optional | Set to **scheme**. | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "brand": "brand2",
  "cvc": "cvc2",
  "encryptedCard": "encryptedCard0",
  "encryptedCardNumber": "encryptedCardNumber6",
  "encryptedExpiryMonth": "encryptedExpiryMonth4"
}
```

