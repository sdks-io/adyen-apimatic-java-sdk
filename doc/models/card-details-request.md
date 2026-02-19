
# Card Details Request

## Structure

`CardDetailsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CardNumber` | `String` | Optional | A minimum of the first six digits of the card number. The full card number gives the best result.<br><br>You must be [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide) to collect raw card data. Alternatively, you can use the `encryptedCardNumber` field. | String getCardNumber() | setCardNumber(String cardNumber) |
| `CountryCode` | `String` | Optional | The shopper country.<br><br>Format: [ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2)<br>Example: NL or DE | String getCountryCode() | setCountryCode(String countryCode) |
| `EncryptedCardNumber` | `String` | Optional | The encrypted card number.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedCardNumber() | setEncryptedCardNumber(String encryptedCardNumber) |
| `MerchantAccount` | `String` | Required | The merchant account identifier, with which you want to process the transaction. | String getMerchantAccount() | setMerchantAccount(String merchantAccount) |
| `SupportedBrands` | `List<String>` | Optional | The card brands you support. This is the [`brands`](https://docs.adyen.com/api-explorer/Checkout/latest/post/paymentMethods#responses-200-paymentMethods-brands) array from your [`/paymentMethods`](https://docs.adyen.com/api-explorer/#/CheckoutService/latest/post/paymentMethods) response.<br><br>If not included, our API uses the ones configured for your merchant account and, if provided, the country code. | List<String> getSupportedBrands() | setSupportedBrands(List<String> supportedBrands) |

## Example (as JSON)

```json
{
  "cardNumber": "cardNumber2",
  "countryCode": "countryCode8",
  "encryptedCardNumber": "encryptedCardNumber4",
  "merchantAccount": "merchantAccount8",
  "supportedBrands": [
    "supportedBrands5",
    "supportedBrands4"
  ]
}
```

