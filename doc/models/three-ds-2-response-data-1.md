
# Three Ds 2 Response Data 1

Response of the 3D Secure 2 authentication.

## Structure

`ThreeDs2ResponseData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AcsChallengeMandated` | `String` | Optional | - | String getAcsChallengeMandated() | setAcsChallengeMandated(String acsChallengeMandated) |
| `AcsOperatorId` | `String` | Optional | - | String getAcsOperatorId() | setAcsOperatorId(String acsOperatorId) |
| `AcsReferenceNumber` | `String` | Optional | - | String getAcsReferenceNumber() | setAcsReferenceNumber(String acsReferenceNumber) |
| `AcsSignedContent` | `String` | Optional | - | String getAcsSignedContent() | setAcsSignedContent(String acsSignedContent) |
| `AcsTransId` | `String` | Optional | - | String getAcsTransId() | setAcsTransId(String acsTransId) |
| `AcsUrl` | `String` | Optional | - | String getAcsUrl() | setAcsUrl(String acsUrl) |
| `AuthenticationType` | `String` | Optional | - | String getAuthenticationType() | setAuthenticationType(String authenticationType) |
| `CardHolderInfo` | `String` | Optional | - | String getCardHolderInfo() | setCardHolderInfo(String cardHolderInfo) |
| `CavvAlgorithm` | `String` | Optional | - | String getCavvAlgorithm() | setCavvAlgorithm(String cavvAlgorithm) |
| `ChallengeIndicator` | `String` | Optional | - | String getChallengeIndicator() | setChallengeIndicator(String challengeIndicator) |
| `DsReferenceNumber` | `String` | Optional | - | String getDsReferenceNumber() | setDsReferenceNumber(String dsReferenceNumber) |
| `DsTransId` | `String` | Optional | - | String getDsTransId() | setDsTransId(String dsTransId) |
| `ExemptionIndicator` | `String` | Optional | - | String getExemptionIndicator() | setExemptionIndicator(String exemptionIndicator) |
| `MessageVersion` | `String` | Optional | - | String getMessageVersion() | setMessageVersion(String messageVersion) |
| `RiskScore` | `String` | Optional | - | String getRiskScore() | setRiskScore(String riskScore) |
| `SdkEphemPubKey` | `String` | Optional | - | String getSdkEphemPubKey() | setSdkEphemPubKey(String sdkEphemPubKey) |
| `ThreeDsServerTransId` | `String` | Optional | - | String getThreeDsServerTransId() | setThreeDsServerTransId(String threeDsServerTransId) |
| `TransStatus` | `String` | Optional | - | String getTransStatus() | setTransStatus(String transStatus) |
| `TransStatusReason` | `String` | Optional | - | String getTransStatusReason() | setTransStatusReason(String transStatusReason) |

## Example (as JSON)

```json
{
  "acsChallengeMandated": "acsChallengeMandated0",
  "acsOperatorID": "acsOperatorID0",
  "acsReferenceNumber": "acsReferenceNumber0",
  "acsSignedContent": "acsSignedContent6",
  "acsTransID": "acsTransID0"
}
```

