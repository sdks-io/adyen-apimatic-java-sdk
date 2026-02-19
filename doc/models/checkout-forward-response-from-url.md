
# Checkout Forward Response From Url

## Structure

`CheckoutForwardResponseFromUrl`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Body` | `String` | Optional | The body of the response Adyen received from the third party, in string format. | String getBody() | setBody(String body) |
| `Headers` | `Map<String, String>` | Optional | The HTTP headers of the response Adyen received from the third party. | Map<String, String> getHeaders() | setHeaders(Map<String, String> headers) |
| `Status` | `Integer` | Optional | The HTTP status of the response Adyen received from the third party. | Integer getStatus() | setStatus(Integer status) |

## Example (as JSON)

```json
{
  "body": "body0",
  "headers": {
    "key0": "headers7",
    "key1": "headers8",
    "key2": "headers9"
  },
  "status": 152
}
```

