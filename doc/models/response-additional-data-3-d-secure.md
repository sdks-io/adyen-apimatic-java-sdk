
# Response Additional Data 3 D Secure

## Structure

`ResponseAdditionalData3DSecure`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CardHolderInfo` | `String` | Optional | Information provided by the issuer to the cardholder. If this field is present, you need to display this information to the cardholder. | String getCardHolderInfo() | setCardHolderInfo(String cardHolderInfo) |
| `Cavv` | `String` | Optional | The Cardholder Authentication Verification Value (CAVV) for the 3D Secure authentication session, as a Base64-encoded 20-byte array. | String getCavv() | setCavv(String cavv) |
| `CavvAlgorithm` | `String` | Optional | The CAVV algorithm used. | String getCavvAlgorithm() | setCavvAlgorithm(String cavvAlgorithm) |
| `ScaExemptionRequested` | `String` | Optional | Shows the [exemption type](https://docs.adyen.com/payments-fundamentals/psd2-sca-compliance-and-implementation-guide#specifypreferenceinyourapirequest) that Adyen requested for the payment.<br><br>Possible values:<br><br>* **lowValue**<br>* **secureCorporate**<br>* **trustedBeneficiary**<br>* **transactionRiskAnalysis** | String getScaExemptionRequested() | setScaExemptionRequested(String scaExemptionRequested) |
| `Threeds2CardEnrolled` | `Boolean` | Optional | Indicates whether a card is enrolled for 3D Secure 2. | Boolean getThreeds2CardEnrolled() | setThreeds2CardEnrolled(Boolean threeds2CardEnrolled) |

## Example (as JSON)

```json
{
  "cardHolderInfo": "cardHolderInfo6",
  "cavv": "cavv6",
  "cavvAlgorithm": "cavvAlgorithm4",
  "scaExemptionRequested": "scaExemptionRequested4",
  "threeds2.cardEnrolled": false
}
```

