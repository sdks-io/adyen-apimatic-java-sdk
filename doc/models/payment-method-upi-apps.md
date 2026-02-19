
# Payment Method Upi Apps

## Structure

`PaymentMethodUpiApps`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | The unique identifier of this app, to submit in requests to /payments. | String getId() | setId(String id) |
| `Name` | `String` | Required | A localized name of the app. | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "id": "id8",
  "name": "name8"
}
```

