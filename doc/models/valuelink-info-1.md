
# Valuelink Info 1

Details to provide if `type` is **valuelink**.

## Structure

`ValuelinkInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AuthorisationMid` | `String` | Required | Authorisation Mid | String getAuthorisationMid() | setAuthorisationMid(String authorisationMid) |
| `PinSupport` | [`PinSupport`](../../doc/models/pin-support.md) | Required | PIN Support. For ecommerce, PIN is required. | PinSupport getPinSupport() | setPinSupport(PinSupport pinSupport) |
| `SubmitterId` | `String` | Optional | Submitter ID | String getSubmitterId() | setSubmitterId(String submitterId) |
| `TerminalId` | `String` | Optional | Terminal ID | String getTerminalId() | setTerminalId(String terminalId) |

## Example (as JSON)

```json
{
  "authorisationMid": "authorisationMid8",
  "pinSupport": "PIN",
  "submitterId": "submitterId4",
  "terminalId": "terminalId0"
}
```

