
# Terminal Connectivity Ethernet

## Structure

`TerminalConnectivityEthernet`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IpAddress` | `String` | Optional | The terminal's ethernet IP address. | String getIpAddress() | setIpAddress(String ipAddress) |
| `LinkNegotiation` | `String` | Optional | The ethernet link negotiation that the terminal uses. | String getLinkNegotiation() | setLinkNegotiation(String linkNegotiation) |
| `MacAddress` | `String` | Optional | The terminal's ethernet MAC address. | String getMacAddress() | setMacAddress(String macAddress) |

## Example (as JSON)

```json
{
  "ipAddress": "ipAddress6",
  "linkNegotiation": "linkNegotiation0",
  "macAddress": "macAddress2"
}
```

