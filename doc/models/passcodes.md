
# Passcodes

## Structure

`Passcodes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AdminMenuPin` | `String` | Optional | The passcode for the Admin menu and the Settings menu.<br><br>**Constraints**: *Maximum Length*: `6` | String getAdminMenuPin() | setAdminMenuPin(String adminMenuPin) |
| `RefundPin` | `String` | Optional | The passcode for referenced and unreferenced refunds on standalone terminals.<br><br>**Constraints**: *Maximum Length*: `6` | String getRefundPin() | setRefundPin(String refundPin) |
| `ScreenLockPin` | `String` | Optional | The passcode to unlock the terminal screen after a timeout.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `6` | String getScreenLockPin() | setScreenLockPin(String screenLockPin) |
| `TxMenuPin` | `String` | Optional | The passcode for the Transactions menu.<br><br>**Constraints**: *Maximum Length*: `6` | String getTxMenuPin() | setTxMenuPin(String txMenuPin) |

## Example (as JSON)

```json
{
  "adminMenuPin": "adminMenuPin8",
  "refundPin": "refundPin2",
  "screenLockPin": "screenLockPin2",
  "txMenuPin": "txMenuPin2"
}
```

