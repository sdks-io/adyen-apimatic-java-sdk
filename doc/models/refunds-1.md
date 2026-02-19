
# Refunds 1

Settings for refunds.

## Structure

`Refunds1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Referenced` | [`Referenced1`](../../doc/models/referenced-1.md) | Optional | Settings for referenced refunds. | Referenced1 getReferenced() | setReferenced(Referenced1 referenced) |
| `Unreferenced` | [`Unreferenced2`](../../doc/models/unreferenced-2.md) | Optional | Settings for unreferenced refunds. | Unreferenced2 getUnreferenced() | setUnreferenced(Unreferenced2 unreferenced) |

## Example (as JSON)

```json
{
  "referenced": {
    "enableStandaloneRefunds": false
  },
  "unreferenced": {
    "enableUnreferencedRefunds": false
  }
}
```

