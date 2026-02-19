
# Response Additional Data Card

## Structure

`ResponseAdditionalDataCard`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CardBin` | `String` | Optional | The first six digits of the card number.<br><br>This is the [Bank Identification Number (BIN)](https://docs.adyen.com/get-started-with-adyen/payment-glossary#bank-identification-number-bin) for card numbers with a six-digit BIN.<br><br>Example: 521234 | String getCardBin() | setCardBin(String cardBin) |
| `CardHolderName` | `String` | Optional | The cardholder name passed in the payment request. | String getCardHolderName() | setCardHolderName(String cardHolderName) |
| `CardIssuingBank` | `String` | Optional | The bank or the financial institution granting lines of credit through card association branded payment cards. This information can be included when available. | String getCardIssuingBank() | setCardIssuingBank(String cardIssuingBank) |
| `CardIssuingCountry` | `String` | Optional | The country where the card was issued.<br><br>Example: US | String getCardIssuingCountry() | setCardIssuingCountry(String cardIssuingCountry) |
| `CardIssuingCurrency` | `String` | Optional | The currency in which the card is issued, if this information is available. Provided as the currency code or currency number from the ISO-4217 standard.<br><br>Example: USD | String getCardIssuingCurrency() | setCardIssuingCurrency(String cardIssuingCurrency) |
| `CardPaymentMethod` | `String` | Optional | The card payment method used for the transaction.<br><br>Example: amex | String getCardPaymentMethod() | setCardPaymentMethod(String cardPaymentMethod) |
| `CardProductId` | [`CardProductId`](../../doc/models/card-product-id.md) | Optional | The Card Product ID represents the type of card following card scheme product definitions and can be returned for Adyen Acquiring service level payments.<br><br>Possible values Visa:<br><br>* **A** - Visa Traditional<br>* **B** - Visa Traditional Rewards<br>* **C** - Visa Signature<br>* **D** - Visa Signature Preferred<br>* **F** - Visa Classic<br><br>Possible values Mastercard:<br><br>* **MCC** - Mastercard Card<br>* **MCE** - Mastercard Electronic Card<br>* **MCF** - Mastercard Corporate Fleet Card<br>* **MCG** - Gold Mastercard Card<br>* **MCH** - Mastercard Premium Charge<br>* **MCI** - Mastercard Select Debit | CardProductId getCardProductId() | setCardProductId(CardProductId cardProductId) |
| `CardSummary` | `String` | Optional | The last four digits of a card number.<br><br>> Returned only in case of a card payment. | String getCardSummary() | setCardSummary(String cardSummary) |
| `IssuerBin` | `String` | Optional | The first eight digits of the card number. Only returned if the card number is 16 digits or more.<br><br>This is the [Bank Identification Number (BIN)](https://docs.adyen.com/get-started-with-adyen/payment-glossary#bank-identification-number-bin) for card numbers with an eight-digit BIN.<br><br>Example: 52123423 | String getIssuerBin() | setIssuerBin(String issuerBin) |

## Example (as JSON)

```json
{
  "cardBin": "cardBin4",
  "cardHolderName": "cardHolderName2",
  "cardIssuingBank": "cardIssuingBank4",
  "cardIssuingCountry": "cardIssuingCountry4",
  "cardIssuingCurrency": "cardIssuingCurrency2"
}
```

