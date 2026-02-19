
# We Chat Pay Mini Program

*This model accepts additional fields of type Object.*

## Structure

`WeChatPayMiniProgram`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AppId` | `String` | Optional | - | String getAppId() | setAppId(String appId) |
| `CheckoutAttemptId` | `String` | Optional | The checkout attempt identifier. | String getCheckoutAttemptId() | setCheckoutAttemptId(String checkoutAttemptId) |
| `Openid` | `String` | Optional | - | String getOpenid() | setOpenid(String openid) |
| `RecurringDetailReference` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token. | String getRecurringDetailReference() | setRecurringDetailReference(String recurringDetailReference) |
| `SdkData` | `String` | Optional | Base64-encoded JSON object containing SDK related parameters required by the SDK<br><br>**Constraints**: *Maximum Length*: `50000` | String getSdkData() | setSdkData(String sdkData) |
| `StoredPaymentMethodId` | `String` | Optional | This is the `recurringDetailReference` returned in the response when you created the token.<br><br>**Constraints**: *Maximum Length*: `64` | String getStoredPaymentMethodId() | setStoredPaymentMethodId(String storedPaymentMethodId) |
| `Type` | [`Type51`](../../doc/models/type-51.md) | Optional | **wechatpayMiniProgram**<br><br>**Default**: `Type51.WECHATPAYMINIPROGRAM` | Type51 getType() | setType(Type51 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "type": "wechatpayMiniProgram",
  "appId": "appId2",
  "checkoutAttemptId": "checkoutAttemptId2",
  "openid": "openid6",
  "recurringDetailReference": "recurringDetailReference6",
  "sdkData": "sdkData6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

