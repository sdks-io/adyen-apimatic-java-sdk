
# Three Ds 2 Request Data 2

Request fields for 3D Secure 2. To check if any of the following fields are required for your integration, refer to [Online payments](https://docs.adyen.com/online-payments) or [Classic integration](https://docs.adyen.com/classic-integration) documentation.

## Structure

`ThreeDs2RequestData2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AcctInfo` | [`AcctInfo1`](../../doc/models/acct-info-1.md) | Optional | Additional information about the cardholder’s account provided by the 3DS Requestor. | AcctInfo1 getAcctInfo() | setAcctInfo(AcctInfo1 acctInfo) |
| `AcctType` | [`AcctType`](../../doc/models/acct-type.md) | Optional | Indicates the type of account. For example, for a multi-account card product. Length: 2 characters. Allowed values:<br><br>* **01** — Not applicable<br>* **02** — Credit<br>* **03** — Debit<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | AcctType getAcctType() | setAcctType(AcctType acctType) |
| `AcquirerBin` | `String` | Optional | Required for [authentication-only integration](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only). The acquiring BIN enrolled for 3D Secure 2. This string should match the value that you will use in the authorisation. Use 123456 on the Test platform. | String getAcquirerBin() | setAcquirerBin(String acquirerBin) |
| `AcquirerMerchantId` | `String` | Optional | Required for [authentication-only integration](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only). The merchantId that is enrolled for 3D Secure 2 by the merchant's acquirer. This string should match the value that you will use in the authorisation. Use 123456 on the Test platform. | String getAcquirerMerchantId() | setAcquirerMerchantId(String acquirerMerchantId) |
| `AddrMatch` | [`AddrMatch`](../../doc/models/addr-match.md) | Optional | Indicates whether the cardholder shipping address and cardholder billing address are the same. Allowed values:<br><br>* **Y** — Shipping address matches billing address.<br>* **N** — Shipping address does not match billing address.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `1` | AddrMatch getAddrMatch() | setAddrMatch(AddrMatch addrMatch) |
| `AuthenticationOnly` | `Boolean` | Optional | If set to true, you will only perform the [3D Secure 2 authentication](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only), and not the payment authorisation.<br><br>**Default**: `false` | Boolean getAuthenticationOnly() | setAuthenticationOnly(Boolean authenticationOnly) |
| `ChallengeIndicator` | [`ChallengeIndicator`](../../doc/models/challenge-indicator.md) | Optional | Possibility to specify a preference for receiving a challenge from the issuer.<br>Allowed values:<br><br>* `noPreference`<br>* `requestNoChallenge`<br>* `requestChallenge`<br>* `requestChallengeAsMandate` | ChallengeIndicator getChallengeIndicator() | setChallengeIndicator(ChallengeIndicator challengeIndicator) |
| `DeviceChannel` | `String` | Required | The environment of the shopper.<br>Allowed values:<br><br>* `app`<br>* `browser` | String getDeviceChannel() | setDeviceChannel(String deviceChannel) |
| `DeviceRenderOptions` | [`DeviceRenderOptions2`](../../doc/models/device-render-options-2.md) | Optional | Display options for the 3D Secure 2 SDK.<br>Optional and only for `deviceChannel` **app**. | DeviceRenderOptions2 getDeviceRenderOptions() | setDeviceRenderOptions(DeviceRenderOptions2 deviceRenderOptions) |
| `HomePhone` | [`Phone3`](../../doc/models/phone-3.md) | Optional | The home phone number provided by the cardholder. The phone number must consist of a country code, followed by the number. If the value you provide does not follow the guidelines, we do not submit it for authentication.<br><br>> Required for Visa and JCB transactions that require 3D Secure 2 authentication, if you did not include the `shopperEmail`, and did not send the shopper's phone number in `telephoneNumber`. | Phone3 getHomePhone() | setHomePhone(Phone3 homePhone) |
| `Mcc` | `String` | Optional | Required for merchants that have been enrolled for 3D Secure 2 by another party than Adyen, mostly [authentication-only integrations](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only). The `mcc` is a four-digit code with which the previously given `acquirerMerchantID` is registered at the scheme. | String getMcc() | setMcc(String mcc) |
| `MerchantName` | `String` | Optional | Required for [authentication-only integration](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only). The merchant name that the issuer presents to the shopper if they get a challenge. We recommend to use the same value that you will use in the authorization. Maximum length is 40 characters.<br><br>> Optional for a [full 3D Secure 2 integration](https://docs.adyen.com/online-payments/3d-secure/native-3ds2/api-integration). Use this field if you are enrolled for 3D Secure 2 with us and want to override the merchant name already configured on your account. | String getMerchantName() | setMerchantName(String merchantName) |
| `MessageVersion` | `String` | Optional | The `messageVersion` value indicating the 3D Secure 2 protocol version. | String getMessageVersion() | setMessageVersion(String messageVersion) |
| `MobilePhone` | [`Phone1`](../../doc/models/phone-1.md) | Optional | The mobile phone number provided by the cardholder. The phone number must consist of a country code, followed by the number. If the value you provide does not follow the guidelines, we do not submit it for authentication.<br><br>> Required for Visa and JCB transactions that require 3D Secure 2 authentication, if you did not include the `shopperEmail`, and did not send the shopper's phone number in `telephoneNumber`. | Phone1 getMobilePhone() | setMobilePhone(Phone1 mobilePhone) |
| `NotificationUrl` | `String` | Optional | URL to where the issuer should send the `CRes`. Required if you are not using components for `channel` **Web** or if you are using classic integration `deviceChannel` **browser**. | String getNotificationUrl() | setNotificationUrl(String notificationUrl) |
| `PayTokenInd` | `Boolean` | Optional | Value **true** indicates that the transaction was de-tokenised prior to being received by the ACS. | Boolean getPayTokenInd() | setPayTokenInd(Boolean payTokenInd) |
| `PaymentAuthenticationUseCase` | `String` | Optional | Indicates the type of payment for which an authentication is requested (message extension) | String getPaymentAuthenticationUseCase() | setPaymentAuthenticationUseCase(String paymentAuthenticationUseCase) |
| `PurchaseInstalData` | `String` | Optional | Indicates the maximum number of authorisations permitted for instalment payments. Length: 1–3 characters.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `3` | String getPurchaseInstalData() | setPurchaseInstalData(String purchaseInstalData) |
| `RecurringExpiry` | `String` | Optional | Date after which no further authorisations shall be performed. Format: YYYYMMDD | String getRecurringExpiry() | setRecurringExpiry(String recurringExpiry) |
| `RecurringFrequency` | `String` | Optional | Indicates the minimum number of days between authorisations. Maximum length: 4 characters.<br><br>**Constraints**: *Maximum Length*: `4` | String getRecurringFrequency() | setRecurringFrequency(String recurringFrequency) |
| `SdkAppId` | `String` | Optional | The `sdkAppID` value as received from the 3D Secure 2 SDK.<br>Required for `deviceChannel` set to **app**. | String getSdkAppId() | setSdkAppId(String sdkAppId) |
| `SdkEncData` | `String` | Optional | The `sdkEncData` value as received from the 3D Secure 2 SDK.<br>Required for `deviceChannel` set to **app**. | String getSdkEncData() | setSdkEncData(String sdkEncData) |
| `SdkEphemPubKey` | [`SdkEphemPubKey3`](../../doc/models/sdk-ephem-pub-key-3.md) | Optional | The `sdkEphemPubKey` value as received from the 3D Secure 2 SDK.<br>Required for `deviceChannel` set to **app**. | SdkEphemPubKey3 getSdkEphemPubKey() | setSdkEphemPubKey(SdkEphemPubKey3 sdkEphemPubKey) |
| `SdkMaxTimeout` | `Integer` | Optional | The maximum amount of time in minutes for the 3D Secure 2 authentication process.<br>Optional and only for `deviceChannel` set to **app**. Defaults to **60** minutes.<br><br>**Default**: `60` | Integer getSdkMaxTimeout() | setSdkMaxTimeout(Integer sdkMaxTimeout) |
| `SdkReferenceNumber` | `String` | Optional | The `sdkReferenceNumber` value as received from the 3D Secure 2 SDK.<br>Only for `deviceChannel` set to **app**. | String getSdkReferenceNumber() | setSdkReferenceNumber(String sdkReferenceNumber) |
| `SdkTransId` | `String` | Optional | The `sdkTransID` value as received from the 3D Secure 2 SDK.<br>Only for `deviceChannel` set to **app**. | String getSdkTransId() | setSdkTransId(String sdkTransId) |
| `SdkVersion` | `String` | Optional | Version of the 3D Secure 2 mobile SDK.<br>Only for `deviceChannel` set to **app**. | String getSdkVersion() | setSdkVersion(String sdkVersion) |
| `ThreeDsCompInd` | `String` | Optional | Completion indicator for the device fingerprinting. | String getThreeDsCompInd() | setThreeDsCompInd(String threeDsCompInd) |
| `ThreeDsRequestorAuthenticationInd` | `String` | Optional | Indicates the type of Authentication request. | String getThreeDsRequestorAuthenticationInd() | setThreeDsRequestorAuthenticationInd(String threeDsRequestorAuthenticationInd) |
| `ThreeDsRequestorAuthenticationInfo` | [`ThreeDsRequestorAuthenticationInfo1`](../../doc/models/three-ds-requestor-authentication-info-1.md) | Optional | Information about how the 3DS Requestor authenticated the cardholder before or during the transaction | ThreeDsRequestorAuthenticationInfo1 getThreeDsRequestorAuthenticationInfo() | setThreeDsRequestorAuthenticationInfo(ThreeDsRequestorAuthenticationInfo1 threeDsRequestorAuthenticationInfo) |
| `ThreeDsRequestorChallengeInd` | [`ThreeDsRequestorChallengeInd`](../../doc/models/three-ds-requestor-challenge-ind.md) | Optional | Indicates whether a challenge is requested for this transaction. Possible values:<br><br>* **01** — No preference<br>* **02** — No challenge requested<br>* **03** — Challenge requested (3DS Requestor preference)<br>* **04** — Challenge requested (Mandate)<br>* **05** — No challenge (transactional risk analysis is already performed)<br>* **06** — Data Only | ThreeDsRequestorChallengeInd getThreeDsRequestorChallengeInd() | setThreeDsRequestorChallengeInd(ThreeDsRequestorChallengeInd threeDsRequestorChallengeInd) |
| `ThreeDsRequestorId` | `String` | Optional | Required for [authentication-only integration](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only) for Visa. Unique 3D Secure requestor identifier assigned by the Directory Server when you enrol for 3D Secure 2. | String getThreeDsRequestorId() | setThreeDsRequestorId(String threeDsRequestorId) |
| `ThreeDsRequestorName` | `String` | Optional | Required for [authentication-only integration](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only) for Visa. Unique 3D Secure requestor name assigned by the Directory Server when you enrol for 3D Secure 2. | String getThreeDsRequestorName() | setThreeDsRequestorName(String threeDsRequestorName) |
| `ThreeDsRequestorPriorAuthenticationInfo` | [`ThreeDsRequestorPriorAuthenticationInfo1`](../../doc/models/three-ds-requestor-prior-authentication-info-1.md) | Optional | Information about how the 3DS Requestor authenticated the cardholder as part of a previous 3DS transaction. | ThreeDsRequestorPriorAuthenticationInfo1 getThreeDsRequestorPriorAuthenticationInfo() | setThreeDsRequestorPriorAuthenticationInfo(ThreeDsRequestorPriorAuthenticationInfo1 threeDsRequestorPriorAuthenticationInfo) |
| `ThreeDsRequestorUrl` | `String` | Optional | URL of the (customer service) website that will be shown to the shopper in case of technical errors during the 3D Secure 2 process. | String getThreeDsRequestorUrl() | setThreeDsRequestorUrl(String threeDsRequestorUrl) |
| `TransType` | [`TransType`](../../doc/models/trans-type.md) | Optional | Identifies the type of transaction being authenticated. Length: 2 characters. Allowed values:<br><br>* **01** — Goods/Service Purchase<br>* **03** — Check Acceptance<br>* **10** — Account Funding<br>* **11** — Quasi-Cash Transaction<br>* **28** — Prepaid Activation and Load<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | TransType getTransType() | setTransType(TransType transType) |
| `TransactionType` | [`TransactionType`](../../doc/models/transaction-type.md) | Optional | Identify the type of the transaction being authenticated. | TransactionType getTransactionType() | setTransactionType(TransactionType transactionType) |
| `WhiteListStatus` | `String` | Optional | The `whiteListStatus` value returned from a previous 3D Secure 2 transaction, only applicable for 3D Secure 2 protocol version 2.2.0. | String getWhiteListStatus() | setWhiteListStatus(String whiteListStatus) |
| `WorkPhone` | [`Phone2`](../../doc/models/phone-2.md) | Optional | The work phone number provided by the cardholder. The phone number must consist of a country code, followed by the number. If the value you provide does not follow the guidelines, we do not submit it for authentication.<br><br>> Required for Visa and JCB transactions that require 3D Secure 2 authentication, if you did not include the `shopperEmail`, and did not send the shopper's phone number in `telephoneNumber`. | Phone2 getWorkPhone() | setWorkPhone(Phone2 workPhone) |

## Example (as JSON)

```json
{
  "authenticationOnly": false,
  "deviceChannel": "deviceChannel8",
  "sdkMaxTimeout": 60,
  "acctInfo": {
    "chAccAgeInd": "05",
    "chAccChange": "chAccChange8",
    "chAccChangeInd": "01",
    "chAccPwChange": "chAccPwChange8",
    "chAccPwChangeInd": "03"
  },
  "acctType": "03",
  "acquirerBIN": "acquirerBIN6",
  "acquirerMerchantID": "acquirerMerchantID4",
  "addrMatch": "Y"
}
```

