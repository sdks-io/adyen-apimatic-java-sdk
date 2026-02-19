
# Response Additional Data Common

## Structure

`ResponseAdditionalDataCommon`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AcquirerAccountCode` | `String` | Optional | The name of the Adyen acquirer account.<br><br>Example: PayPalSandbox_TestAcquirer<br><br>> Only relevant for PayPal transactions. | String getAcquirerAccountCode() | setAcquirerAccountCode(String acquirerAccountCode) |
| `AcquirerCode` | `String` | Optional | The name of the acquirer processing the payment request.<br><br>Example: TestPmmAcquirer | String getAcquirerCode() | setAcquirerCode(String acquirerCode) |
| `AcquirerReference` | `String` | Optional | The reference number that can be used for reconciliation in case a non-Adyen acquirer is used for settlement.<br><br>Example: 7C9N3FNBKT9 | String getAcquirerReference() | setAcquirerReference(String acquirerReference) |
| `Alias` | `String` | Optional | The Adyen alias of the card.<br><br>Example: H167852639363479 | String getAlias() | setAlias(String alias) |
| `AliasType` | `String` | Optional | The type of the card alias.<br><br>Example: Default | String getAliasType() | setAliasType(String aliasType) |
| `AuthCode` | `String` | Optional | Authorisation code:<br><br>* When the payment is authorised successfully, this field holds the authorisation code for the payment.<br>* When the payment is not authorised, this field is empty.<br><br>Example: 58747 | String getAuthCode() | setAuthCode(String authCode) |
| `AuthorisationMid` | `String` | Optional | Merchant ID known by the acquirer. | String getAuthorisationMid() | setAuthorisationMid(String authorisationMid) |
| `AuthorisedAmountCurrency` | `String` | Optional | The currency of the authorised amount, as a three-character [ISO currency code](https://docs.adyen.com/development-resources/currency-codes). | String getAuthorisedAmountCurrency() | setAuthorisedAmountCurrency(String authorisedAmountCurrency) |
| `AuthorisedAmountValue` | `String` | Optional | Value of the amount authorised.<br><br>This amount is represented in minor units according to the [following table](https://docs.adyen.com/development-resources/currency-codes). | String getAuthorisedAmountValue() | setAuthorisedAmountValue(String authorisedAmountValue) |
| `AvsResult` | `String` | Optional | The AVS result code of the payment, which provides information about the outcome of the AVS check.<br><br>For possible values, see [AVS](https://docs.adyen.com/risk-management/configure-standard-risk-rules/consistency-rules#billing-address-does-not-match-cardholder-address-avs). | String getAvsResult() | setAvsResult(String avsResult) |
| `AvsResultRaw` | `String` | Optional | Raw AVS result received from the acquirer, where available.<br><br>Example: D | String getAvsResultRaw() | setAvsResultRaw(String avsResultRaw) |
| `Bic` | `String` | Optional | BIC of a bank account.<br><br>Example: TESTNL01<br><br>> Only relevant for SEPA Direct Debit transactions. | String getBic() | setBic(String bic) |
| `CoBrandedWith` | `String` | Optional | Includes the co-branded card information. | String getCoBrandedWith() | setCoBrandedWith(String coBrandedWith) |
| `CvcResult` | `String` | Optional | The result of CVC verification. | String getCvcResult() | setCvcResult(String cvcResult) |
| `CvcResultRaw` | `String` | Optional | The raw result of CVC verification. | String getCvcResultRaw() | setCvcResultRaw(String cvcResultRaw) |
| `DsTransId` | `String` | Optional | Supported for 3D Secure 2. The unique transaction identifier assigned by the DS to identify a single transaction. | String getDsTransId() | setDsTransId(String dsTransId) |
| `Eci` | `String` | Optional | The Electronic Commerce Indicator returned from the schemes for the 3DS payment session.<br><br>Example: 02 | String getEci() | setEci(String eci) |
| `ExpiryDate` | `String` | Optional | The expiry date on the card.<br><br>Example: 6/2016<br><br>> Returned only in case of a card payment. | String getExpiryDate() | setExpiryDate(String expiryDate) |
| `ExtraCostsCurrency` | `String` | Optional | The currency of the extra amount charged due to additional amounts set in the skin used in the HPP payment request.<br><br>Example: EUR | String getExtraCostsCurrency() | setExtraCostsCurrency(String extraCostsCurrency) |
| `ExtraCostsValue` | `String` | Optional | The value of the extra amount charged due to additional amounts set in the skin used in the HPP payment request. The amount is in minor units. | String getExtraCostsValue() | setExtraCostsValue(String extraCostsValue) |
| `FraudCheckItemNrFraudCheckname` | `String` | Optional | The fraud score due to a particular fraud check. The fraud check name is found in the key of the key-value pair. | String getFraudCheckItemNrFraudCheckname() | setFraudCheckItemNrFraudCheckname(String fraudCheckItemNrFraudCheckname) |
| `FraudManualReview` | `String` | Optional | Indicates if the payment is sent to manual review. | String getFraudManualReview() | setFraudManualReview(String fraudManualReview) |
| `FraudResultType` | [`FraudResultType`](../../doc/models/fraud-result-type.md) | Optional | The fraud result properties of the payment. Possible values:<br><br>* AMBER<br>* GREEN<br>* RED | FraudResultType getFraudResultType() | setFraudResultType(FraudResultType fraudResultType) |
| `FraudRiskLevel` | [`FraudRiskLevel`](../../doc/models/fraud-risk-level.md) | Optional | The risk level of the transaction as classified by the [machine learning](https://docs.adyen.com/risk-management/configure-your-risk-profile/machine-learning-rules/) fraud risk rule. The risk level indicates the likelihood that a transaction will result in a fraudulent dispute. Possible values:<br><br>* veryLow<br>* low<br>* medium<br>* high<br>* veryHigh | FraudRiskLevel getFraudRiskLevel() | setFraudRiskLevel(FraudRiskLevel fraudRiskLevel) |
| `FundingSource` | `String` | Optional | Information regarding the funding type of the card. The possible return values are:<br><br>* CHARGE<br><br>* CREDIT<br><br>* DEBIT<br><br>* PREPAID<br><br>* PREPAID_RELOADABLE<br><br>* PREPAID_NONRELOADABLE<br><br>* DEFFERED_DEBIT<br><br>> This functionality requires additional configuration on Adyen's end. To enable it, contact the Support Team.<br><br>For receiving this field in the notification, enable **Include Funding Source** in **Notifications** > **Additional settings**. | String getFundingSource() | setFundingSource(String fundingSource) |
| `FundsAvailability` | `String` | Optional | Indicates availability of funds.<br><br>Visa:<br><br>* "I" (fast funds are supported)<br>* "N" (otherwise)<br><br>Mastercard:<br><br>* "I" (product type is Prepaid or Debit, or issuing country is in CEE/HGEM list)<br>* "N" (otherwise)<br><br>> Returned when you verify a card BIN or estimate costs, and only if payoutEligible is "Y" or "D". | String getFundsAvailability() | setFundsAvailability(String fundsAvailability) |
| `InferredRefusalReason` | `String` | Optional | Provides the more granular indication of why a transaction was refused. When a transaction fails with either "Refused", "Restricted Card", "Transaction Not Permitted", "Not supported" or "DeclinedNon Generic" refusalReason from the issuer, Adyen cross references its PSP-wide data for extra insight into the refusal reason. If an inferred refusal reason is available, the `inferredRefusalReason`, field is populated and the `refusalReason`, is set to "Not Supported".<br><br>Possible values:<br><br>* 3D Secure Mandated<br><br>* Closed Account<br><br>* ContAuth Not Supported<br><br>* CVC Mandated<br><br>* Ecommerce Not Allowed<br><br>* Crossborder Not Supported<br><br>* Card Updated<br><br>* Low Authrate Bin<br><br>* Non-reloadable prepaid card | String getInferredRefusalReason() | setInferredRefusalReason(String inferredRefusalReason) |
| `IsCardCommercial` | `String` | Optional | Indicates if the card is used for business purposes only. | String getIsCardCommercial() | setIsCardCommercial(String isCardCommercial) |
| `IssuerCountry` | `String` | Optional | The issuing country of the card based on the BIN list that Adyen maintains.<br><br>Example: JP | String getIssuerCountry() | setIssuerCountry(String issuerCountry) |
| `LiabilityShift` | `String` | Optional | A Boolean value indicating whether a liability shift was offered for this payment. | String getLiabilityShift() | setLiabilityShift(String liabilityShift) |
| `McBankNetReferenceNumber` | `String` | Optional | The `mcBankNetReferenceNumber`, is a minimum of six characters and a maximum of nine characters long.<br><br>> Contact Support Team to enable this field. | String getMcBankNetReferenceNumber() | setMcBankNetReferenceNumber(String mcBankNetReferenceNumber) |
| `MerchantAdviceCode` | `String` | Optional | The Merchant Advice Code (MAC) can be returned by Mastercard issuers for refused payments. If present, the MAC contains information about why the payment failed, and whether it can be retried.<br><br>For more information see [Mastercard Merchant Advice Codes](https://docs.adyen.com/development-resources/raw-acquirer-responses#mastercard-merchant-advice-codes). | String getMerchantAdviceCode() | setMerchantAdviceCode(String merchantAdviceCode) |
| `MerchantReference` | `String` | Optional | The reference provided for the transaction. | String getMerchantReference() | setMerchantReference(String merchantReference) |
| `NetworkTxReference` | `String` | Optional | Returned in the response if you are not tokenizing with Adyen and are using the Merchant-initiated transactions (MIT) framework from Mastercard or Visa.<br><br>This contains either the Mastercard Trace ID or the Visa Transaction ID. | String getNetworkTxReference() | setNetworkTxReference(String networkTxReference) |
| `OwnerName` | `String` | Optional | The owner name of a bank account.<br><br>Only relevant for SEPA Direct Debit transactions. | String getOwnerName() | setOwnerName(String ownerName) |
| `PaymentAccountReference` | `String` | Optional | The Payment Account Reference (PAR) value links a network token with the underlying primary account number (PAN). The PAR value consists of 29 uppercase alphanumeric characters. | String getPaymentAccountReference() | setPaymentAccountReference(String paymentAccountReference) |
| `PaymentMethod` | `String` | Optional | The payment method used in the transaction. | String getPaymentMethod() | setPaymentMethod(String paymentMethod) |
| `PaymentMethodVariant` | `String` | Optional | The Adyen sub-variant of the payment method used for the payment request.<br><br>For more information, refer to [PaymentMethodVariant](https://docs.adyen.com/development-resources/paymentmethodvariant).<br><br>Example: mcpro | String getPaymentMethodVariant() | setPaymentMethodVariant(String paymentMethodVariant) |
| `PayoutEligible` | `String` | Optional | Indicates whether a payout is eligible or not for this card.<br><br>Visa:<br><br>* "Y"<br>* "N"<br><br>Mastercard:<br><br>* "Y" (domestic and cross-border)<br><br>* "D" (only domestic)<br><br>* "N" (no MoneySend)<br><br>* "U" (unknown) | String getPayoutEligible() | setPayoutEligible(String payoutEligible) |
| `RealtimeAccountUpdaterStatus` | `String` | Optional | The response code from the Real Time Account Updater service.<br><br>Possible return values are:<br><br>* CardChanged<br><br>* CardExpiryChanged<br><br>* CloseAccount<br><br>* ContactCardAccountHolder | String getRealtimeAccountUpdaterStatus() | setRealtimeAccountUpdaterStatus(String realtimeAccountUpdaterStatus) |
| `ReceiptFreeText` | `String` | Optional | Message to be displayed on the terminal. | String getReceiptFreeText() | setReceiptFreeText(String receiptFreeText) |
| `RecurringContractTypes` | `String` | Optional | The recurring contract types applicable to the transaction. | String getRecurringContractTypes() | setRecurringContractTypes(String recurringContractTypes) |
| `RecurringFirstPspReference` | `String` | Optional | The `pspReference`, of the first recurring payment that created the recurring detail.<br><br>This functionality requires additional configuration on Adyen's end. To enable it, contact the Support Team. | String getRecurringFirstPspReference() | setRecurringFirstPspReference(String recurringFirstPspReference) |
| `RecurringRecurringDetailReference` | `String` | Optional | The reference that uniquely identifies the recurring transaction. | String getRecurringRecurringDetailReference() | setRecurringRecurringDetailReference(String recurringRecurringDetailReference) |
| `RecurringShopperReference` | `String` | Optional | The provided reference of the shopper for a recurring transaction. | String getRecurringShopperReference() | setRecurringShopperReference(String recurringShopperReference) |
| `RecurringProcessingModel` | [`RecurringProcessingModel7`](../../doc/models/recurring-processing-model-7.md) | Optional | The processing model used for the recurring transaction. | RecurringProcessingModel7 getRecurringProcessingModel() | setRecurringProcessingModel(RecurringProcessingModel7 recurringProcessingModel) |
| `Referred` | `String` | Optional | If the payment is referred, this field is set to true.<br><br>This field is unavailable if the payment is referred and is usually not returned with ecommerce transactions.<br><br>Example: true | String getReferred() | setReferred(String referred) |
| `RefusalReasonRaw` | `String` | Optional | Raw refusal reason received from the acquirer, where available.<br><br>Example: AUTHORISED | String getRefusalReasonRaw() | setRefusalReasonRaw(String refusalReasonRaw) |
| `RequestAmount` | `String` | Optional | The amount of the payment request. | String getRequestAmount() | setRequestAmount(String requestAmount) |
| `RequestCurrencyCode` | `String` | Optional | The currency of the payment request. | String getRequestCurrencyCode() | setRequestCurrencyCode(String requestCurrencyCode) |
| `ShopperInteraction` | `String` | Optional | The shopper interaction type of the payment request.<br><br>Example: Ecommerce | String getShopperInteraction() | setShopperInteraction(String shopperInteraction) |
| `ShopperReference` | `String` | Optional | The shopperReference passed in the payment request.<br><br>Example: AdyenTestShopperXX | String getShopperReference() | setShopperReference(String shopperReference) |
| `TerminalId` | `String` | Optional | The terminal ID used in a point-of-sale payment.<br><br>Example: 06022622 | String getTerminalId() | setTerminalId(String terminalId) |
| `ThreeDAuthenticated` | `String` | Optional | A Boolean value indicating whether 3DS authentication was completed on this payment.<br><br>Example: true | String getThreeDAuthenticated() | setThreeDAuthenticated(String threeDAuthenticated) |
| `ThreeDAuthenticatedResponse` | `String` | Optional | The raw 3DS authentication result from the card issuer.<br><br>Example: N | String getThreeDAuthenticatedResponse() | setThreeDAuthenticatedResponse(String threeDAuthenticatedResponse) |
| `ThreeDOffered` | `String` | Optional | A Boolean value indicating whether 3DS was offered for this payment.<br><br>Example: true | String getThreeDOffered() | setThreeDOffered(String threeDOffered) |
| `ThreeDOfferedResponse` | `String` | Optional | The raw enrollment result from the 3DS directory services of the card schemes.<br><br>Example: Y | String getThreeDOfferedResponse() | setThreeDOfferedResponse(String threeDOfferedResponse) |
| `ThreeDsVersion` | `String` | Optional | The 3D Secure 2 version. | String getThreeDsVersion() | setThreeDsVersion(String threeDsVersion) |
| `TokenizationShopperReference` | `String` | Optional | The reference for the shopper that you sent when tokenizing the payment details. | String getTokenizationShopperReference() | setTokenizationShopperReference(String tokenizationShopperReference) |
| `TokenizationStoreOperationType` | [`TokenizationStoreOperationType`](../../doc/models/tokenization-store-operation-type.md) | Optional | The operation performed on the token. Possible values:<br><br>* **created**: the token has been created.<br>* **updated**: the existing token has been updated.<br>* **alreadyExisting**: the details have already been stored. | TokenizationStoreOperationType getTokenizationStoreOperationType() | setTokenizationStoreOperationType(TokenizationStoreOperationType tokenizationStoreOperationType) |
| `TokenizationStoredPaymentMethodId` | `String` | Optional | The reference that uniquely identifies tokenized payment details. | String getTokenizationStoredPaymentMethodId() | setTokenizationStoredPaymentMethodId(String tokenizationStoredPaymentMethodId) |
| `VisaTransactionId` | `String` | Optional | The `visaTransactionId`, has a fixed length of 15 numeric characters.<br><br>> Contact Support Team to enable this field. | String getVisaTransactionId() | setVisaTransactionId(String visaTransactionId) |
| `Xid` | `String` | Optional | The 3DS transaction ID of the 3DS session sent in notifications. The value is Base64-encoded and is returned for transactions with directoryResponse 'N' or 'Y'.<br><br>Example: ODgxNDc2MDg2MDExODk5MAAAAAA= | String getXid() | setXid(String xid) |

## Example (as JSON)

```json
{
  "cvcResult": "1 Matches",
  "cvcResultRaw": "M",
  "acquirerAccountCode": "acquirerAccountCode4",
  "acquirerCode": "acquirerCode0",
  "acquirerReference": "acquirerReference2",
  "alias": "alias0",
  "aliasType": "aliasType0"
}
```

