
# Card 2

The payment method used by the shopper.

## Structure

`Card2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingSequenceNumber` | `String` | Optional | The sequence number for the debit. For example, send **2** if this is the second debit for the subscription. The sequence number is included in the notification sent to the shopper. | String getBillingSequenceNumber() | setBillingSequenceNumber(String billingSequenceNumber) |
| `Brand` | `String` | Optional | Secondary brand of the card. For example: **plastix**, **hmclub**. | String getBrand() | setBrand(String brand) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `CupsecureplusSmscode` | `String` | Optional | - | String getCupsecureplusSmscode() | setCupsecureplusSmscode(String cupsecureplusSmscode) |
| `Cvc` | `String` | Optional | The card verification code. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getCvc() | setCvc(String cvc) |
| `EncryptedCard` | `String` | Optional | Only include this for JSON Web Encryption (JWE) implementations. The JWE-encrypted card details.<br><br>**Constraints**: *Maximum Length*: `40000` | String getEncryptedCard() | setEncryptedCard(String encryptedCard) |
| `EncryptedCardNumber` | `String` | Optional | The encrypted card number.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedCardNumber() | setEncryptedCardNumber(String encryptedCardNumber) |
| `EncryptedExpiryMonth` | `String` | Optional | The encrypted card expiry month.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedExpiryMonth() | setEncryptedExpiryMonth(String encryptedExpiryMonth) |
| `EncryptedExpiryYear` | `String` | Optional | The encrypted card expiry year.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedExpiryYear() | setEncryptedExpiryYear(String encryptedExpiryYear) |
| `EncryptedPassword` | `String` | Optional | This field contains an encrypted, one-time password or an authentication code provided by the cardholder.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedPassword() | setEncryptedPassword(String encryptedPassword) |
| `EncryptedSecurityCode` | `String` | Optional | The encrypted card verification code.<br><br>**Constraints**: *Maximum Length*: `15000` | String getEncryptedSecurityCode() | setEncryptedSecurityCode(String encryptedSecurityCode) |
| `ExpiryMonth` | `String` | Optional | The card expiry month. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional | The card expiry year. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `FastlaneData` | `String` | Optional | The encoded fastlane data blob | String getFastlaneData() | setFastlaneData(String fastlaneData) |
| `FundingSource` | [`FundingSource`](../../doc/models/funding-source.md) | Optional | The funding source that should be used when multiple sources are available. For Brazilian combo cards, by default the funding source is credit. To use debit, set this value to **debit**. | FundingSource getFundingSource() | setFundingSource(FundingSource fundingSource) |
| `HolderName` | `String` | Optional | The name of the card holder.<br><br>**Constraints**: *Maximum Length*: `15000` | String getHolderName() | setHolderName(String holderName) |
| `NetworkPaymentReference` | `String` | Optional | The transaction identifier from card schemes. This is the [`networkTxReference`](https://docs.adyen.com/api-explorer/Checkout/latest/post/payments#responses-200-additionalData-ResponseAdditionalDataCommon-networkTxReference) from the response to the first payment. | String getNetworkPaymentReference() | setNetworkPaymentReference(String networkPaymentReference) |
| `Number` | `String` | Optional | The card number. Only collect raw card data if you are [fully PCI compliant](https://docs.adyen.com/development-resources/pci-dss-compliance-guide). | String getNumber() | setNumber(String number) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `ShopperNotificationReference` | `String` | Optional | The `shopperNotificationReference` returned in the response when you requested to notify the shopper. Used only for recurring payments in India. | String getShopperNotificationReference() | setShopperNotificationReference(String shopperNotificationReference) |
| `SrcCorrelationId` | `String` | Optional | An identifier used for the Click to Pay transaction. | String getSrcCorrelationId() | setSrcCorrelationId(String srcCorrelationId) |
| `SrcDigitalCardId` | `String` | Optional | The SRC reference for the Click to Pay token. | String getSrcDigitalCardId() | setSrcDigitalCardId(String srcDigitalCardId) |
| `SrcScheme` | `String` | Optional | The scheme that is being used for Click to Pay. | String getSrcScheme() | setSrcScheme(String srcScheme) |
| `SrcTokenReference` | `String` | Optional | The reference for the Click to Pay token. | String getSrcTokenReference() | setSrcTokenReference(String srcTokenReference) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `ThreeDs2SdkVersion` | `String` | Optional | Required for mobile integrations. Version of the 3D Secure 2 mobile SDK.<br><br>**Constraints**: *Maximum Length*: `12` | String getThreeDs2SdkVersion() | setThreeDs2SdkVersion(String threeDs2SdkVersion) |
| `Type` | [`Type12`](../../doc/models/type-12.md) | Optional | Default payment method details. Common for scheme payment methods, and for simple payment method details.<br><br>**Default**: `Type12.SCHEME` | Type12 getType() | setType(Type12 type) |

## Example (as JSON)

```json
{
  "type": "scheme",
  "billingSequenceNumber": "billingSequenceNumber8",
  "brand": "brand2",
  "checkoutAttemptId": "checkoutAttemptId4",
  "cupsecureplus.smscode": "cupsecureplus.smscode6",
  "cvc": "cvc2"
}
```

