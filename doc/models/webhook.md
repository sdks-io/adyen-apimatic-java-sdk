
# Webhook

## Structure

`Webhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Links` | [`WebhookLinks2`](../../doc/models/webhook-links-2.md) | Optional | References to resources connected with this webhook. | WebhookLinks2 getLinks() | setLinks(WebhookLinks2 links) |
| `AcceptsExpiredCertificate` | `Boolean` | Optional | Indicates if expired SSL certificates are accepted. Default value: **false**. | Boolean getAcceptsExpiredCertificate() | setAcceptsExpiredCertificate(Boolean acceptsExpiredCertificate) |
| `AcceptsSelfSignedCertificate` | `Boolean` | Optional | Indicates if self-signed SSL certificates are accepted. Default value: **false**. | Boolean getAcceptsSelfSignedCertificate() | setAcceptsSelfSignedCertificate(Boolean acceptsSelfSignedCertificate) |
| `AcceptsUntrustedRootCertificate` | `Boolean` | Optional | Indicates if untrusted SSL certificates are accepted. Default value: **false**. | Boolean getAcceptsUntrustedRootCertificate() | setAcceptsUntrustedRootCertificate(Boolean acceptsUntrustedRootCertificate) |
| `AccountReference` | `String` | Optional | Reference to the account the webook is set on. | String getAccountReference() | setAccountReference(String accountReference) |
| `Active` | `boolean` | Required | Indicates if the webhook configuration is active. The field must be **true** for you to receive webhooks about events related an account. | boolean getActive() | setActive(boolean active) |
| `AdditionalSettings` | [`AdditionalSettingsResponse1`](../../doc/models/additional-settings-response-1.md) | Optional | Additional shopper and transaction information to be included in your [standard webhooks](https://docs.adyen.com/development-resources/webhooks/webhook-types/#event-codes). Find out more about the available [additional settings](https://docs.adyen.com/development-resources/webhooks/additional-settings). | AdditionalSettingsResponse1 getAdditionalSettings() | setAdditionalSettings(AdditionalSettingsResponse1 additionalSettings) |
| `CertificateAlias` | `String` | Optional | The alias of our SSL certificate. When you receive a notification from us, the alias from the HMAC signature will match this alias. | String getCertificateAlias() | setCertificateAlias(String certificateAlias) |
| `CommunicationFormat` | [`CommunicationFormat`](../../doc/models/communication-format.md) | Required | Format or protocol for receiving webhooks. Possible values:<br><br>* **soap**<br>* **http**<br>* **json** | CommunicationFormat getCommunicationFormat() | setCommunicationFormat(CommunicationFormat communicationFormat) |
| `Description` | `String` | Optional | Your description for this webhook configuration. | String getDescription() | setDescription(String description) |
| `EncryptionProtocol` | [`EncryptionProtocol`](../../doc/models/encryption-protocol.md) | Optional | SSL version to access the public webhook URL specified in the `url` field. Possible values:<br><br>* **TLSv1.3**<br>* **TLSv1.2**<br>* **HTTP** - Only allowed on Test environment.<br><br>If not specified, the webhook will use `sslVersion`: **TLSv1.2**. | EncryptionProtocol getEncryptionProtocol() | setEncryptionProtocol(EncryptionProtocol encryptionProtocol) |
| `FilterMerchantAccountType` | [`FilterMerchantAccountType1`](../../doc/models/filter-merchant-account-type-1.md) | Optional | Shows how merchant accounts are included in company-level webhooks. Possible values:<br><br>* **includeAccounts**<br>* **excludeAccounts**<br>* **allAccounts**: Includes all merchant accounts, and does not require specifying `filterMerchantAccounts`. | FilterMerchantAccountType1 getFilterMerchantAccountType() | setFilterMerchantAccountType(FilterMerchantAccountType1 filterMerchantAccountType) |
| `FilterMerchantAccounts` | `List<String>` | Optional | A list of merchant account names that are included or excluded from receiving the webhook. Inclusion or exclusion is based on the value defined for `filterMerchantAccountType`.<br><br>Required if `filterMerchantAccountType` is either:<br><br>* **includeAccounts**<br>* **excludeAccounts**<br><br>Not needed for `filterMerchantAccountType`: **allAccounts**. | List<String> getFilterMerchantAccounts() | setFilterMerchantAccounts(List<String> filterMerchantAccounts) |
| `HasError` | `Boolean` | Optional | Indicates if the webhook configuration has errors that need troubleshooting. If the value is **true**, troubleshoot the configuration using the [testing endpoint](https://docs.adyen.com/api-explorer/#/ManagementService/v1/post/companies/{companyId}/webhooks/{webhookid}/test). | Boolean getHasError() | setHasError(Boolean hasError) |
| `HasPassword` | `Boolean` | Optional | Indicates if the webhook is password protected. | Boolean getHasPassword() | setHasPassword(Boolean hasPassword) |
| `HmacKeyCheckValue` | `String` | Optional | The [checksum](https://en.wikipedia.org/wiki/Key_checksum_value) of the HMAC key generated for this webhook. You can use this value to uniquely identify the HMAC key configured for this webhook. | String getHmacKeyCheckValue() | setHmacKeyCheckValue(String hmacKeyCheckValue) |
| `Id` | `String` | Optional | Unique identifier for this webhook. | String getId() | setId(String id) |
| `NetworkType` | [`NetworkType2`](../../doc/models/network-type-2.md) | Optional | Network type for Terminal API details webhooks. | NetworkType2 getNetworkType() | setNetworkType(NetworkType2 networkType) |
| `PopulateSoapActionHeader` | `Boolean` | Optional | Indicates if the SOAP action header needs to be populated. Default value: **false**.<br><br>Only applies if `communicationFormat`: **soap**. | Boolean getPopulateSoapActionHeader() | setPopulateSoapActionHeader(Boolean populateSoapActionHeader) |
| `Type` | `String` | Required | The type of webhook. Possible values are:<br><br>- **standard**<br>- **account-settings-notification**<br>- **banktransfer-notification**<br>- **boletobancario-notification**<br>- **directdebit-notification**<br>- **ach-notification-of-change-notification**<br>- **direct-debit-notice-of-change-notification**<br>- **pending-notification**<br>- **ideal-notification**<br>- **ideal-pending-notification**<br>- **report-notification**<br>- **terminal-api-notification**<br>- **terminal-settings**<br>- **terminal-boarding**<br><br>Find out more about [standard webhooks](https://docs.adyen.com/development-resources/webhooks/webhook-types/#event-codes) and [other types of webhooks](https://docs.adyen.com/development-resources/webhooks/webhook-types/#other-webhooks). | String getType() | setType(String type) |
| `Url` | `String` | Required | Public URL where webhooks will be sent, for example **https://www.domain.com/webhook-endpoint**. | String getUrl() | setUrl(String url) |
| `Username` | `String` | Optional | Username to access the webhook URL. | String getUsername() | setUsername(String username) |

## Example (as JSON)

```json
{
  "active": false,
  "communicationFormat": "soap",
  "encryptionProtocol": "TLSv1.2",
  "type": "type4",
  "url": "http://www.adyen.com",
  "_links": {
    "company": {
      "href": "href2"
    },
    "generateHmac": {
      "href": "href6"
    },
    "merchant": {
      "href": "href6"
    },
    "self": {
      "href": "href0"
    },
    "testWebhook": {
      "href": "href6"
    }
  },
  "acceptsExpiredCertificate": false,
  "acceptsSelfSignedCertificate": false,
  "acceptsUntrustedRootCertificate": false,
  "accountReference": "accountReference6"
}
```

