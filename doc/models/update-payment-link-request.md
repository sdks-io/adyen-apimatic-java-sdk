
# Update Payment Link Request

## Structure

`UpdatePaymentLinkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | `String` | Required, Constant | Status of the payment link. Possible values:<br><br>* **expired**<br><br>**Value**: `"expired"` | String getStatus() | setStatus(String status) |

## Example (as JSON)

```json
{
  "status": "expired"
}
```

