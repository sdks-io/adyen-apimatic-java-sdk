
# Cancel Order Response

## Structure

`CancelOrderResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PspReference` | `String` | Required | A unique reference of the cancellation request. | String getPspReference() | setPspReference(String pspReference) |
| `ResultCode` | `String` | Required, Constant | The result of the cancellation request.<br><br>Possible values:<br><br>* **Received** – Indicates the cancellation has successfully been received by Adyen, and will be processed.<br><br>**Value**: `"Received"` | String getResultCode() | setResultCode(String resultCode) |

## Example (as JSON)

```json
{
  "pspReference": "pspReference2",
  "resultCode": "Received"
}
```

