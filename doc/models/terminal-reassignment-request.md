
# Terminal Reassignment Request

## Structure

`TerminalReassignmentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CompanyId` | `String` | Optional | The unique identifier of the company account to which the terminal is reassigned. | String getCompanyId() | setCompanyId(String companyId) |
| `Inventory` | `Boolean` | Optional | Must be specified when reassigning terminals to a merchant account:<br><br>- If set to **true**, reassigns terminals to the inventory of the merchant account and the terminals cannot process transactions.<br><br>- If set to **false**, reassigns terminals directly to the merchant account and the terminals can process transactions. | Boolean getInventory() | setInventory(Boolean inventory) |
| `MerchantId` | `String` | Optional | The unique identifier of the merchant account to which the terminal is reassigned. When reassigning terminals to a merchant account, you must specify the `inventory` field. | String getMerchantId() | setMerchantId(String merchantId) |
| `StoreId` | `String` | Optional | The unique identifier of the store to which the terminal is reassigned. | String getStoreId() | setStoreId(String storeId) |

## Example (as JSON)

```json
{
  "companyId": "companyId0",
  "inventory": false,
  "merchantId": "merchantId6",
  "storeId": "storeId6"
}
```

