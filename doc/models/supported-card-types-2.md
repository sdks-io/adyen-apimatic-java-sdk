
# Supported Card Types 2

The type of card for which the terminal accepts store-and-forward payments. You can specify multiple card types.

## Structure

`SupportedCardTypes2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Credit` | `Boolean` | Optional | Set to **true** to accept credit cards. | Boolean getCredit() | setCredit(Boolean credit) |
| `Debit` | `Boolean` | Optional | Set to **true** to accept debit cards. | Boolean getDebit() | setDebit(Boolean debit) |
| `DeferredDebit` | `Boolean` | Optional | Set to **true** to accept cards that allow deferred debit. | Boolean getDeferredDebit() | setDeferredDebit(Boolean deferredDebit) |
| `Prepaid` | `Boolean` | Optional | Set to **true** to accept prepaid cards. | Boolean getPrepaid() | setPrepaid(Boolean prepaid) |
| `Unknown` | `Boolean` | Optional | Set to **true** to accept card types for which the terminal can't determine the funding source while offline. | Boolean getUnknown() | setUnknown(Boolean unknown) |

## Example (as JSON)

```json
{
  "credit": false,
  "debit": false,
  "deferredDebit": false,
  "prepaid": false,
  "unknown": false
}
```

