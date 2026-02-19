
# Checkout Forward Response From Url 2

The details of the response Adyen received from the third party.

## Structure

`CheckoutForwardResponseFromUrl2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Body` | `String` | Optional | The body of the response Adyen received from the third party, in string format. | String getBody() | setBody(String body) |
| `Headers` | `Map<String, String>` | Optional | The HTTP headers of the response Adyen received from the third party. | Map<String, String> getHeaders() | setHeaders(Map<String, String> headers) |
| `Status` | `Integer` | Optional | The HTTP status of the response Adyen received from the third party. | Integer getStatus() | setStatus(Integer status) |

## Example (as JSON)

```json
{
  "body": "body8",
  "headers": {
    "key0": "headers5",
    "key1": "headers6",
    "key2": "headers7"
  },
  "status": 2
}
```

