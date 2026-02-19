
# Three Ds 2 Result 1

Result of the 3D Secure 2 authentication.

## Structure

`ThreeDs2Result1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthenticationValue` | `String` | Optional | The `authenticationValue` value as defined in the 3D Secure 2 specification. | String getAuthenticationValue() | setAuthenticationValue(String authenticationValue) |
| `CavvAlgorithm` | `String` | Optional | The algorithm used by the ACS to calculate the authentication value, only for Cartes Bancaires integrations. | String getCavvAlgorithm() | setCavvAlgorithm(String cavvAlgorithm) |
| `ChallengeCancel` | [`ChallengeCancel`](../../doc/models/challenge-cancel.md) | Optional | Indicator informing the Access Control Server (ACS) and the Directory Server (DS) that the authentication has been cancelled. For possible values, refer to [3D Secure API reference](https://docs.adyen.com/online-payments/3d-secure/api-reference#mpidata). | ChallengeCancel getChallengeCancel() | setChallengeCancel(ChallengeCancel challengeCancel) |
| `DsTransId` | `String` | Optional | The `dsTransID` value as defined in the 3D Secure 2 specification. | String getDsTransId() | setDsTransId(String dsTransId) |
| `Eci` | `String` | Optional | The `eci` value as defined in the 3D Secure 2 specification. | String getEci() | setEci(String eci) |
| `ExemptionIndicator` | [`ExemptionIndicator`](../../doc/models/exemption-indicator.md) | Optional | Indicates the exemption type that was applied by the issuer to the authentication, if exemption applied.<br>Allowed values:<br><br>* `lowValue`<br>* `secureCorporate`<br>* `trustedBeneficiary`<br>* `transactionRiskAnalysis` | ExemptionIndicator getExemptionIndicator() | setExemptionIndicator(ExemptionIndicator exemptionIndicator) |
| `MessageVersion` | `String` | Optional | The `messageVersion` value as defined in the 3D Secure 2 specification. | String getMessageVersion() | setMessageVersion(String messageVersion) |
| `RiskScore` | `String` | Optional | Risk score calculated by Cartes Bancaires Directory Server (DS). | String getRiskScore() | setRiskScore(String riskScore) |
| `ThreeDsRequestorChallengeInd` | [`ThreeDsRequestorChallengeInd`](../../doc/models/three-ds-requestor-challenge-ind.md) | Optional | Indicates whether a challenge is requested for this transaction. Possible values:<br><br>* **01** — No preference<br>* **02** — No challenge requested<br>* **03** — Challenge requested (3DS Requestor preference)<br>* **04** — Challenge requested (Mandate)<br>* **05** — No challenge (transactional risk analysis is already performed)<br>* **06** — Data Only | ThreeDsRequestorChallengeInd getThreeDsRequestorChallengeInd() | setThreeDsRequestorChallengeInd(ThreeDsRequestorChallengeInd threeDsRequestorChallengeInd) |
| `ThreeDsServerTransId` | `String` | Optional | The `threeDSServerTransID` value as defined in the 3D Secure 2 specification. | String getThreeDsServerTransId() | setThreeDsServerTransId(String threeDsServerTransId) |
| `Timestamp` | `String` | Optional | The `timestamp` value of the 3D Secure 2 authentication. | String getTimestamp() | setTimestamp(String timestamp) |
| `TransStatus` | `String` | Optional | The `transStatus` value as defined in the 3D Secure 2 specification. | String getTransStatus() | setTransStatus(String transStatus) |
| `TransStatusReason` | `String` | Optional | Provides information on why the `transStatus` field has the specified value. For possible values, refer to [our docs](https://docs.adyen.com/online-payments/3d-secure/api-reference#possible-transstatusreason-values). | String getTransStatusReason() | setTransStatusReason(String transStatusReason) |
| `WhiteListStatus` | `String` | Optional | The `whiteListStatus` value as defined in the 3D Secure 2 specification. | String getWhiteListStatus() | setWhiteListStatus(String whiteListStatus) |

## Example (as JSON)

```json
{
  "authenticationValue": "authenticationValue4",
  "cavvAlgorithm": "cavvAlgorithm2",
  "challengeCancel": "02",
  "dsTransID": "dsTransID8",
  "eci": "eci2"
}
```

