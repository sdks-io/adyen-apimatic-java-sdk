
# Create Company Webhook Request

## Structure

`CreateCompanyWebhookRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AcceptsExpiredCertificate` | `Boolean` | Optional | Indicates if expired SSL certificates are accepted. Default value: **false**. | Boolean getAcceptsExpiredCertificate() | setAcceptsExpiredCertificate(Boolean acceptsExpiredCertificate) |
| `AcceptsSelfSignedCertificate` | `Boolean` | Optional | Indicates if self-signed SSL certificates are accepted. Default value: **false**. | Boolean getAcceptsSelfSignedCertificate() | setAcceptsSelfSignedCertificate(Boolean acceptsSelfSignedCertificate) |
| `AcceptsUntrustedRootCertificate` | `Boolean` | Optional | Indicates if untrusted SSL certificates are accepted. Default value: **false**. | Boolean getAcceptsUntrustedRootCertificate() | setAcceptsUntrustedRootCertificate(Boolean acceptsUntrustedRootCertificate) |
| `Active` | `boolean` | Required | Indicates if the webhook configuration is active. The field must be **true** for us to send webhooks about events related an account. | boolean getActive() | setActive(boolean active) |
| `AdditionalSettings` | [`AdditionalSettings1`](../../doc/models/additional-settings-1.md) | Optional | Additional shopper and transaction information to be included in your [standard webhooks](https://docs.adyen.com/development-resources/webhooks/webhook-types/#event-codes). Find out more about the available [additional settings](https://docs.adyen.com/development-resources/webhooks/additional-settings). | AdditionalSettings1 getAdditionalSettings() | setAdditionalSettings(AdditionalSettings1 additionalSettings) |
| `CommunicationFormat` | [`CommunicationFormat`](../../doc/models/communication-format.md) | Required | Format or protocol for receiving webhooks. Possible values:<br><br>* **soap**<br>* **http**<br>* **json** | CommunicationFormat getCommunicationFormat() | setCommunicationFormat(CommunicationFormat communicationFormat) |
| `Description` | `String` | Optional | Your description for this webhook configuration. | String getDescription() | setDescription(String description) |
| `EncryptionProtocol` | [`EncryptionProtocol`](../../doc/models/encryption-protocol.md) | Optional | SSL version to access the public webhook URL specified in the `url` field. Possible values:<br><br>* **TLSv1.3**<br>* **TLSv1.2**<br>* **HTTP** - Only allowed on Test environment.<br><br>If not specified, the webhook will use `sslVersion`: **TLSv1.2**. | EncryptionProtocol getEncryptionProtocol() | setEncryptionProtocol(EncryptionProtocol encryptionProtocol) |
| `FilterMerchantAccountType` | [`FilterMerchantAccountType`](../../doc/models/filter-merchant-account-type.md) | Required | Shows how merchant accounts are filtered when configuring the webhook.<br><br>Possible values:<br><br>* **allAccounts** : Includes all merchant accounts, and does not require specifying `filterMerchantAccounts`.<br>* **includeAccounts** : The webhook is configured for the merchant accounts listed in `filterMerchantAccounts`.<br>* **excludeAccounts** : The webhook is not configured for the merchant accounts listed in `filterMerchantAccounts`. | FilterMerchantAccountType getFilterMerchantAccountType() | setFilterMerchantAccountType(FilterMerchantAccountType filterMerchantAccountType) |
| `FilterMerchantAccounts` | `List<String>` | Required | A list of merchant account names that are included or excluded from receiving the webhook. Inclusion or exclusion is based on the value defined for `filterMerchantAccountType`.<br><br>Required if `filterMerchantAccountType` is either:<br><br>* **includeAccounts**<br>* **excludeAccounts**<br><br>Not needed for `filterMerchantAccountType`: **allAccounts**. | List<String> getFilterMerchantAccounts() | setFilterMerchantAccounts(List<String> filterMerchantAccounts) |
| `NetworkType` | [`NetworkType`](../../doc/models/network-type.md) | Optional | Network type for Terminal API notification webhooks. Possible values:<br><br>* **public**<br>* **local**<br><br>Default Value: **public**. | NetworkType getNetworkType() | setNetworkType(NetworkType networkType) |
| `Password` | `String` | Optional | Password to access the webhook URL. | String getPassword() | setPassword(String password) |
| `PopulateSoapActionHeader` | `Boolean` | Optional | Indicates if the SOAP action header needs to be populated. Default value: **false**.<br><br>Only applies if `communicationFormat`: **soap**. | Boolean getPopulateSoapActionHeader() | setPopulateSoapActionHeader(Boolean populateSoapActionHeader) |
| `Type` | `String` | Required | The type of webhook that is being created. Possible values are:<br><br>- **standard**<br>- **account-settings-notification**<br>- **banktransfer-notification**<br>- **boletobancario-notification**<br>- **directdebit-notification**<br>- **ach-notification-of-change-notification**<br>- **direct-debit-notice-of-change-notification**<br>- **pending-notification**<br>- **ideal-notification**<br>- **ideal-pending-notification**<br>- **report-notification**<br>- **rreq-notification**<br>- **terminal-settings**<br>- **terminal-boarding**<br><br>Find out more about [standard webhooks](https://docs.adyen.com/development-resources/webhooks/webhook-types/#event-codes) and [other types of webhooks](https://docs.adyen.com/development-resources/webhooks/webhook-types/#other-webhooks). | String getType() | setType(String type) |
| `Url` | `String` | Required | Public URL where webhooks will be sent, for example **https://www.domain.com/webhook-endpoint**. | String getUrl() | setUrl(String url) |
| `Username` | `String` | Optional | Username to access the webhook URL.<br><br>**Constraints**: *Maximum Length*: `255` | String getUsername() | setUsername(String username) |

## Example (as JSON)

```json
{
  "active": false,
  "communicationFormat": "soap",
  "encryptionProtocol": "TLSv1.2",
  "filterMerchantAccountType": "excludeAccounts",
  "filterMerchantAccounts": [
    "filterMerchantAccounts6",
    "filterMerchantAccounts5",
    "filterMerchantAccounts4"
  ],
  "type": "type0",
  "url": "http://www.adyen.com",
  "acceptsExpiredCertificate": false,
  "acceptsSelfSignedCertificate": false,
  "acceptsUntrustedRootCertificate": false,
  "additionalSettings": {
    "includeEventCodes": [
      "includeEventCodes8"
    ],
    "properties": {
      "key0": false,
      "key1": true
    }
  },
  "description": "description0"
}
```

