
# Notification 2

Configures sending event notifications by pressing a button on a terminal, for example used for pay-at-table.

## Structure

`Notification2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Category` | [`Category`](../../doc/models/category.md) | Optional | The type of event notification sent when you select the notification button. | Category getCategory() | setCategory(Category category) |
| `Details` | `String` | Optional | The text shown in the prompt which opens when you select the notification button. For example, the description of the input box for pay-at-table. | String getDetails() | setDetails(String details) |
| `Enabled` | `Boolean` | Optional | Enables sending event notifications either by pressing the Confirm key on terminals with a keypad or by tapping the event notification button on the terminal screen. | Boolean getEnabled() | setEnabled(Boolean enabled) |
| `ShowButton` | `Boolean` | Optional | Shows or hides the event notification button on the screen of terminal models that have a keypad. | Boolean getShowButton() | setShowButton(Boolean showButton) |
| `Title` | `String` | Optional | The name of the notification button on the terminal screen. | String getTitle() | setTitle(String title) |

## Example (as JSON)

```json
{
  "category": "SaleWakeUp",
  "details": "details8",
  "enabled": false,
  "showButton": false,
  "title": "title6"
}
```

