
# Meal Voucher Fr Info 1

Details to provide if `type` is **mealVoucher_FR**.

## Structure

`MealVoucherFrInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ConecsId` | `String` | Required | Meal Voucher conecsId. Format: digits only | String getConecsId() | setConecsId(String conecsId) |
| `Siret` | `String` | Required | Meal Voucher siret. Format: 14 digits.<br><br>**Constraints**: *Minimum Length*: `14`, *Maximum Length*: `14` | String getSiret() | setSiret(String siret) |
| `SubTypes` | `List<String>` | Required | The list of additional payment methods. Allowed values: **mealVoucher_FR_edenred**, **mealVoucher_FR_groupeup**, **mealVoucher_FR_natixis**, **mealVoucher_FR_sodexo**. | List<String> getSubTypes() | setSubTypes(List<String> subTypes) |

## Example (as JSON)

```json
{
  "conecsId": "conecsId4",
  "siret": "siret8",
  "subTypes": [
    "subTypes1",
    "subTypes2"
  ]
}
```

