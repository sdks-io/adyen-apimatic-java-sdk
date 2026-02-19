
# Terminal

## Structure

`Terminal`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Assignment` | [`TerminalAssignment2`](../../doc/models/terminal-assignment-2.md) | Optional | Indicates the account level to which the terminal is assigned, the [assignment status](https://docs.adyen.com/point-of-sale/automating-terminal-management/assign-terminals-api), and where the terminals is in the process of being reassigned to. | TerminalAssignment2 getAssignment() | setAssignment(TerminalAssignment2 assignment) |
| `Connectivity` | [`TerminalConnectivity2`](../../doc/models/terminal-connectivity-2.md) | Optional | Information about bluetooth, cellular, ethernet and wifi connectivity for the terminal. | TerminalConnectivity2 getConnectivity() | setConnectivity(TerminalConnectivity2 connectivity) |
| `FirmwareVersion` | `String` | Optional | The software release currently in use on the terminal. | String getFirmwareVersion() | setFirmwareVersion(String firmwareVersion) |
| `Id` | `String` | Optional | The unique identifier of the terminal. | String getId() | setId(String id) |
| `InstalledApKs` | [`List<InstalledApKs>`](../../doc/models/installed-ap-ks.md) | Optional | A list of Android apps installed on the terminal. | List<InstalledApKs> getInstalledApKs() | setInstalledApKs(List<InstalledApKs> installedApKs) |
| `LastActivityAt` | `LocalDateTime` | Optional | Date and time of the last activity on the terminal. Not included when the last activity was more than 14 days ago. | LocalDateTime getLastActivityAt() | setLastActivityAt(LocalDateTime lastActivityAt) |
| `LastTransactionAt` | `LocalDateTime` | Optional | Date and time of the last transaction on the terminal. Not included when the last transaction was more than 14 days ago. | LocalDateTime getLastTransactionAt() | setLastTransactionAt(LocalDateTime lastTransactionAt) |
| `Model` | `String` | Optional | The model name of the terminal. | String getModel() | setModel(String model) |
| `RestartLocalTime` | `String` | Optional | The exact time of the terminal reboot, in the timezone of the terminal in **HH:mm** format. | String getRestartLocalTime() | setRestartLocalTime(String restartLocalTime) |
| `SerialNumber` | `String` | Optional | The serial number of the terminal. | String getSerialNumber() | setSerialNumber(String serialNumber) |

## Example (as JSON)

```json
{
  "assignment": {
    "companyId": "companyId6",
    "merchantId": "merchantId2",
    "reassignmentTarget": {
      "companyId": "companyId4",
      "inventory": false,
      "merchantId": "merchantId0",
      "storeId": "storeId8"
    },
    "status": "inventory",
    "storeId": "storeId0"
  },
  "connectivity": {
    "bluetooth": {
      "ipAddress": "ipAddress2",
      "macAddress": "macAddress2"
    },
    "cellular": {
      "iccid": "iccid6",
      "iccid2": "iccid24",
      "status": "deprecated"
    },
    "ethernet": {
      "ipAddress": "ipAddress2",
      "linkNegotiation": "linkNegotiation6",
      "macAddress": "macAddress2"
    },
    "wifi": {
      "ipAddress": "ipAddress8",
      "macAddress": "macAddress6",
      "ssid": "ssid4"
    }
  },
  "firmwareVersion": "firmwareVersion8",
  "id": "id6",
  "installedAPKs": [
    {
      "confirmationDate": "2016-03-13T12:52:32.123Z",
      "packageName": "packageName6",
      "versionName": "versionName6"
    }
  ]
}
```

