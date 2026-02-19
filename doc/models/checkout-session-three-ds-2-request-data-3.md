
# Checkout Session Three Ds 2 Request Data 3

The cardholder phone number need to be part of the authentication message for payment data. It is a requirement for Visa Secure Authentication Data Field Mandate effective August 2024.

## Structure

`CheckoutSessionThreeDs2RequestData3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `HomePhone` | [`Phone3`](../../doc/models/phone-3.md) | Optional | The home phone number provided by the cardholder. The phone number must consist of a country code, followed by the number. If the value you provide does not follow the guidelines, we do not submit it for authentication.<br><br>> Required for Visa and JCB transactions that require 3D Secure 2 authentication, if you did not include the `shopperEmail`, and did not send the shopper's phone number in `telephoneNumber`. | Phone3 getHomePhone() | setHomePhone(Phone3 homePhone) |
| `MobilePhone` | [`Phone1`](../../doc/models/phone-1.md) | Optional | The mobile phone number provided by the cardholder. The phone number must consist of a country code, followed by the number. If the value you provide does not follow the guidelines, we do not submit it for authentication.<br><br>> Required for Visa and JCB transactions that require 3D Secure 2 authentication, if you did not include the `shopperEmail`, and did not send the shopper's phone number in `telephoneNumber`. | Phone1 getMobilePhone() | setMobilePhone(Phone1 mobilePhone) |
| `ThreeDsRequestorChallengeInd` | [`ThreeDsRequestorChallengeInd`](../../doc/models/three-ds-requestor-challenge-ind.md) | Optional | Indicates whether a challenge is requested for this transaction. Possible values:<br><br>* **01** — No preference<br>* **02** — No challenge requested<br>* **03** — Challenge requested (3DS Requestor preference)<br>* **04** — Challenge requested (Mandate)<br>* **05** — No challenge (transactional risk analysis is already performed)<br>* **06** — Data Only | ThreeDsRequestorChallengeInd getThreeDsRequestorChallengeInd() | setThreeDsRequestorChallengeInd(ThreeDsRequestorChallengeInd threeDsRequestorChallengeInd) |
| `WorkPhone` | [`Phone2`](../../doc/models/phone-2.md) | Optional | The work phone number provided by the cardholder. The phone number must consist of a country code, followed by the number. If the value you provide does not follow the guidelines, we do not submit it for authentication.<br><br>> Required for Visa and JCB transactions that require 3D Secure 2 authentication, if you did not include the `shopperEmail`, and did not send the shopper's phone number in `telephoneNumber`. | Phone2 getWorkPhone() | setWorkPhone(Phone2 workPhone) |

## Example (as JSON)

```json
{
  "homePhone": {
    "cc": "cc0",
    "subscriber": "subscriber2"
  },
  "mobilePhone": {
    "cc": "cc4",
    "subscriber": "subscriber6"
  },
  "threeDSRequestorChallengeInd": "03",
  "workPhone": {
    "cc": "cc2",
    "subscriber": "subscriber4"
  }
}
```

