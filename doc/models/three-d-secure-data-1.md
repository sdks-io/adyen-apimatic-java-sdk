
# Three D Secure Data 1

Authentication data produced by an MPI (Mastercard SecureCode, Visa Secure, or Cartes Bancaires).

## Structure

`ThreeDSecureData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthenticationResponse` | [`AuthenticationResponse`](../../doc/models/authentication-response.md) | Optional | In 3D Secure 2, this is the `transStatus` from the challenge result. If the transaction was frictionless, omit this parameter. | AuthenticationResponse getAuthenticationResponse() | setAuthenticationResponse(AuthenticationResponse authenticationResponse) |
| `Cavv` | `String` | Optional | The cardholder authentication value (base64 encoded, 20 bytes in a decoded form). | String getCavv() | setCavv(String cavv) |
| `CavvAlgorithm` | `String` | Optional | The CAVV algorithm used. Include this only for 3D Secure 1. | String getCavvAlgorithm() | setCavvAlgorithm(String cavvAlgorithm) |
| `ChallengeCancel` | [`ChallengeCancel`](../../doc/models/challenge-cancel.md) | Optional | Indicator informing the Access Control Server (ACS) and the Directory Server (DS) that the authentication has been cancelled. For possible values, refer to [3D Secure API reference](https://docs.adyen.com/online-payments/3d-secure/api-reference#mpidata). | ChallengeCancel getChallengeCancel() | setChallengeCancel(ChallengeCancel challengeCancel) |
| `DirectoryResponse` | [`DirectoryResponse`](../../doc/models/directory-response.md) | Optional | In 3D Secure 2, this is the `transStatus` from the `ARes`. | DirectoryResponse getDirectoryResponse() | setDirectoryResponse(DirectoryResponse directoryResponse) |
| `DsTransId` | `String` | Optional | Supported for 3D Secure 2. The unique transaction identifier assigned by the Directory Server (DS) to identify a single transaction. | String getDsTransId() | setDsTransId(String dsTransId) |
| `Eci` | `String` | Optional | The electronic commerce indicator. | String getEci() | setEci(String eci) |
| `RiskScore` | `String` | Optional | Risk score calculated by Directory Server (DS). Required for Cartes Bancaires integrations. | String getRiskScore() | setRiskScore(String riskScore) |
| `ThreeDsVersion` | `String` | Optional | The version of the 3D Secure protocol. | String getThreeDsVersion() | setThreeDsVersion(String threeDsVersion) |
| `TokenAuthenticationVerificationValue` | `String` | Optional | Network token authentication verification value (TAVV). The network token cryptogram. | String getTokenAuthenticationVerificationValue() | setTokenAuthenticationVerificationValue(String tokenAuthenticationVerificationValue) |
| `TransStatusReason` | `String` | Optional | Provides information on why the `transStatus` field has the specified value. For possible values, refer to [our docs](https://docs.adyen.com/online-payments/3d-secure/api-reference#possible-transstatusreason-values). | String getTransStatusReason() | setTransStatusReason(String transStatusReason) |
| `Xid` | `String` | Optional | Supported for 3D Secure 1. The transaction identifier (Base64-encoded, 20 bytes in a decoded form). | String getXid() | setXid(String xid) |

## Example (as JSON)

```json
{
  "authenticationResponse": "Y",
  "cavv": "cavv2",
  "cavvAlgorithm": "cavvAlgorithm8",
  "challengeCancel": "06",
  "directoryResponse": "A"
}
```

