
# Payment Method Issuer

## Structure

`PaymentMethodIssuer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Disabled` | `Boolean` | Optional | A boolean value indicating whether this issuer is unavailable. Can be `true` whenever the issuer is offline.<br><br>**Default**: `false` | Boolean getDisabled() | setDisabled(Boolean disabled) |
| `Id` | `String` | Required | The unique identifier of this issuer, to submit in requests to /payments. | String getId() | setId(String id) |
| `Name` | `String` | Required | A localized name of the issuer. | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "disabled": false,
  "id": "id2",
  "name": "name2"
}
```

