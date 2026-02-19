
# Profile

## Structure

`Profile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthType` | `String` | Required | The type of Wi-Fi network. Possible values: **wpa-psk**, **wpa2-psk**, **wpa-eap**, **wpa2-eap**. | String getAuthType() | setAuthType(String authType) |
| `AutoWifi` | `Boolean` | Optional | Indicates whether to automatically select the best authentication method available. Does not work on older terminal models. | Boolean getAutoWifi() | setAutoWifi(Boolean autoWifi) |
| `BssType` | `String` | Required | Use **infra** for infrastructure-based networks. This applies to most networks. Use **adhoc** only if the communication is p2p-based between base stations. | String getBssType() | setBssType(String bssType) |
| `Channel` | `Integer` | Optional | The channel number of the Wi-Fi network. The recommended setting is **0** for automatic channel selection. | Integer getChannel() | setChannel(Integer channel) |
| `DefaultProfile` | `Boolean` | Optional | Indicates whether this is your preferred wireless network. If **true**, the terminal will try connecting to this network first. | Boolean getDefaultProfile() | setDefaultProfile(Boolean defaultProfile) |
| `DomainSuffix` | `String` | Optional | Specifies the server domain name for EAP-TLS and EAP-PEAP WiFi profiles on Android 11 and above. | String getDomainSuffix() | setDomainSuffix(String domainSuffix) |
| `Eap` | `String` | Optional | For `authType` **wpa-eap** or **wpa2-eap**. Possible values: **tls**, **peap**, **leap**, **fast** | String getEap() | setEap(String eap) |
| `EapCaCert` | [`File1`](../../doc/models/file-1.md) | Optional | For `authType` **wpa-eap** or **wpa2-eap**. The root certificate from the CA that signed the certificate of the RADIUS server that is part of your wireless network. | File1 getEapCaCert() | setEapCaCert(File1 eapCaCert) |
| `EapClientCert` | [`File2`](../../doc/models/file-2.md) | Optional | For `eap` **tls**. The certificate chain for the terminals. All terminals in the same network will use the same EAP client certificate. | File2 getEapClientCert() | setEapClientCert(File2 eapClientCert) |
| `EapClientKey` | [`File3`](../../doc/models/file-3.md) | Optional | For `eap` **tls**. The RSA private key for the client. Include the lines BEGIN RSA PRIVATE KEY and END RSA PRIVATE KEY. | File3 getEapClientKey() | setEapClientKey(File3 eapClientKey) |
| `EapClientPwd` | `String` | Optional | For `eap` **tls**. The password of the RSA key file, if that file is password-protected. | String getEapClientPwd() | setEapClientPwd(String eapClientPwd) |
| `EapIdentity` | `String` | Optional | For `authType` **wpa-eap** or **wpa2-eap**. The EAP-PEAP username from your MS-CHAP account. Must match the configuration of your RADIUS server. | String getEapIdentity() | setEapIdentity(String eapIdentity) |
| `EapIntermediateCert` | [`File4`](../../doc/models/file-4.md) | Optional | For `eap` **tls**. The EAP intermediate certificate. | File4 getEapIntermediateCert() | setEapIntermediateCert(File4 eapIntermediateCert) |
| `EapPwd` | `String` | Optional | For `eap` **peap**. The EAP-PEAP password from your MS-CHAP account. Must match the configuration of your RADIUS server. | String getEapPwd() | setEapPwd(String eapPwd) |
| `HiddenSsid` | `Boolean` | Optional | Indicates if the network doesn't broadcast its SSID. Mandatory for Android terminals, because these terminals rely on this setting to be able to connect to any network. | Boolean getHiddenSsid() | setHiddenSsid(Boolean hiddenSsid) |
| `Name` | `String` | Optional | Your name for the Wi-Fi profile. | String getName() | setName(String name) |
| `Psk` | `String` | Optional | For `authType` **wpa-psk or **wpa2-psk**. The password to the wireless network. | String getPsk() | setPsk(String psk) |
| `Ssid` | `String` | Required | The name of the wireless network. | String getSsid() | setSsid(String ssid) |
| `Wsec` | `String` | Required | The type of encryption. Possible values: **auto**, **ccmp** (recommended), **tkip** | String getWsec() | setWsec(String wsec) |

## Example (as JSON)

```json
{
  "authType": "authType8",
  "autoWifi": false,
  "bssType": "bssType4",
  "channel": 16,
  "defaultProfile": false,
  "domainSuffix": "domainSuffix2",
  "eap": "eap0",
  "ssid": "ssid4",
  "wsec": "wsec6"
}
```

