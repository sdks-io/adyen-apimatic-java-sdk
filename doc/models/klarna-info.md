
# Klarna Info

## Structure

`KlarnaInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AutoCapture` | `Boolean` | Optional | Indicates the status of [Automatic capture](https://docs.adyen.com/online-payments/capture#automatic-capture). Default value: **false**. | Boolean getAutoCapture() | setAutoCapture(Boolean autoCapture) |
| `DisputeEmail` | `String` | Required | The email address for disputes. | String getDisputeEmail() | setDisputeEmail(String disputeEmail) |
| `Region` | [`Region`](../../doc/models/region.md) | Required | The region of operation. For example, **NA**, **EU**, **CH**, **AU**.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | Region getRegion() | setRegion(Region region) |
| `SupportEmail` | `String` | Required | The email address of merchant support. | String getSupportEmail() | setSupportEmail(String supportEmail) |

## Example (as JSON)

```json
{
  "autoCapture": false,
  "disputeEmail": "disputeEmail8",
  "region": "CH",
  "supportEmail": "supportEmail2"
}
```

