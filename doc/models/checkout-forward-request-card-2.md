
# Checkout Forward Request Card 2

The card details.

## Structure

`CheckoutForwardRequestCard2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Cvc` | `String` | Optional | The [card verification code](https://docs.adyen.com/payments-fundamentals/payment-glossary#card-security-code-cvc-cvv-cid) (1-20 characters). Depending on the card brand, it is also known as:<br><br>* CVV2/CVC2 – length: 3 digits<br>* CID – length: 4 digits | String getCvc() | setCvc(String cvc) |
| `EncryptedCardNumber` | `String` | Optional | The encrypted card number. | String getEncryptedCardNumber() | setEncryptedCardNumber(String encryptedCardNumber) |
| `EncryptedExpiryMonth` | `String` | Optional | The encrypted expiryMonth | String getEncryptedExpiryMonth() | setEncryptedExpiryMonth(String encryptedExpiryMonth) |
| `EncryptedExpiryYear` | `String` | Optional | The encrypted card expiry year. | String getEncryptedExpiryYear() | setEncryptedExpiryYear(String encryptedExpiryYear) |
| `EncryptedSecurityCode` | `String` | Optional | The encrypted security code. | String getEncryptedSecurityCode() | setEncryptedSecurityCode(String encryptedSecurityCode) |
| `ExpiryMonth` | `String` | Optional | The card expiry month.<br>Format: 2 digits, zero-padded for single digits. For example:<br><br>* 03 = March<br>* 11 = November | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional | The card expiry year. | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `HolderName` | `String` | Optional | The name of the cardholder. | String getHolderName() | setHolderName(String holderName) |
| `Number` | `String` | Optional | The card number. Only collect raw card data if you are fully [PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide).<br>Format: Do not use separators. | String getNumber() | setNumber(String number) |
| `Type` | [`Type16`](../../doc/models/type-16.md) | Optional | Default payment method details. Common for scheme payment methods, and for simple payment method details.<br><br>**Default**: `Type16.SCHEME` | Type16 getType() | setType(Type16 type) |

## Example (as JSON)

```json
{
  "type": "scheme",
  "cvc": "cvc6",
  "encryptedCardNumber": "encryptedCardNumber0",
  "encryptedExpiryMonth": "encryptedExpiryMonth8",
  "encryptedExpiryYear": "encryptedExpiryYear2",
  "encryptedSecurityCode": "encryptedSecurityCode8"
}
```

