
# Payment Response 9

Action to be taken for completing the payment.

## Structure

`PaymentResponse9`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Action` | [`PaymentResponse9Action`](../../doc/models/containers/payment-response-9-action.md) | Optional | This is a container for one-of cases. | PaymentResponse9Action getAction() | setAction(PaymentResponse9Action action) |
| `AdditionalData` | `Map<String, String>` | Optional | Contains additional information about the payment. Some data fields are included only if you select them first: Go to **Customer Area** > **Developers** > **Additional data**. | Map<String, String> getAdditionalData() | setAdditionalData(Map<String, String> additionalData) |
| `Amount` | [`Amount25`](../../doc/models/amount-25.md) | Optional | Authorised amount in the transaction. | Amount25 getAmount() | setAmount(Amount25 amount) |
| `DonationToken` | `String` | Optional | Donation Token containing payment details for Adyen Giving. | String getDonationToken() | setDonationToken(String donationToken) |
| `FraudResult` | [`FraudResult1`](../../doc/models/fraud-result-1.md) | Optional | The fraud result properties of the payment. | FraudResult1 getFraudResult() | setFraudResult(FraudResult1 fraudResult) |
| `MerchantReference` | `String` | Optional | The reference to uniquely identify a payment. This reference is used in all communication with you about the payment status. We recommend using a unique value per payment; however, it is not a requirement.<br>If you need to provide multiple references for a transaction, separate them with hyphens ("-").<br>Maximum length: 80 characters. | String getMerchantReference() | setMerchantReference(String merchantReference) |
| `Order` | [`CheckoutOrderResponse1`](../../doc/models/checkout-order-response-1.md) | Optional | Contains updated information regarding the order in case order information was provided in the request. | CheckoutOrderResponse1 getOrder() | setOrder(CheckoutOrderResponse1 order) |
| `PaymentMethod` | [`PaymentResponse1`](../../doc/models/payment-response-1.md) | Optional | Details about the payment method used in the transaction.<br>Only returned if `resultCode` is **Authorised**. | PaymentResponse1 getPaymentMethod() | setPaymentMethod(PaymentResponse1 paymentMethod) |
| `PaymentValidations` | [`PaymentResponse2`](../../doc/models/payment-response-2.md) | Optional | The object that contains the validation outcomes.<br>Only returned if `resultCode` is **Authorised** and if you have requested a payment validation in the request. | PaymentResponse2 getPaymentValidations() | setPaymentValidations(PaymentResponse2 paymentValidations) |
| `PspReference` | `String` | Optional | Adyen's 16-character string reference associated with the transaction/request. This value is globally unique; quote it when communicating with us about this request.<br><br>> For payment methods that require a redirect or additional action, you will get this value in the `/payments/details` response. | String getPspReference() | setPspReference(String pspReference) |
| `RefusalReason` | `String` | Optional | If the payment's authorisation is refused or an error occurs during authorisation, this field holds Adyen's mapped reason for the refusal or a description of the error. When a transaction fails, the authorisation response includes `resultCode` and `refusalReason` values.<br><br>For more information, see [Refusal reasons](https://docs.adyen.com/development-resources/refusal-reasons). | String getRefusalReason() | setRefusalReason(String refusalReason) |
| `RefusalReasonCode` | `String` | Optional | Code that specifies the refusal reason. For more information, see [Authorisation refusal reasons](https://docs.adyen.com/development-resources/refusal-reasons). | String getRefusalReasonCode() | setRefusalReasonCode(String refusalReasonCode) |
| `ResultCode` | [`ResultCode1`](../../doc/models/result-code-1.md) | Optional | The result of the payment. For more information, see [Result codes](https://docs.adyen.com/online-payments/payment-result-codes).<br><br>Possible values:<br><br>* **AuthenticationFinished** – The payment has been successfully authenticated with 3D Secure 2. Returned for 3D Secure 2 authentication-only transactions.<br>* **AuthenticationNotRequired** – The transaction does not require 3D Secure authentication. Returned for [standalone authentication-only integrations](https://docs.adyen.com/online-payments/3d-secure/other-3ds-flows/authentication-only).<br>* **Authorised** – The payment was successfully authorised. This state serves as an indicator to proceed with the delivery of goods and services. This is a final state.<br>* **Cancelled** – Indicates the payment has been cancelled (either by the shopper or the merchant) before processing was completed. This is a final state.<br>* **ChallengeShopper** – The issuer requires further shopper interaction before the payment can be authenticated. Returned for 3D Secure 2 transactions.<br>* **Error** – There was an error when the payment was being processed. The reason is given in the `refusalReason` field. This is a final state.<br>* **IdentifyShopper** – The issuer requires the shopper's device fingerprint before the payment can be authenticated. Returned for 3D Secure 2 transactions.<br>* **PartiallyAuthorised** – The payment has been authorised for a partial amount.<br>  This happens for card payments when the merchant supports Partial Authorisations and the cardholder has insufficient funds.<br>* **Pending** – Indicates that it is not possible to obtain the final status of the payment. This can happen if the systems providing final status information for the payment are unavailable, or if the shopper needs to take further action to complete the payment.<br>* **PresentToShopper** – Indicates that the response contains additional information that you need to present to a shopper, so that they can use it to complete a payment.<br>* **Received** – Indicates the payment has successfully been received by Adyen, and will be processed. This is the initial state for all payments.<br>* **RedirectShopper** – Indicates the shopper should be redirected to an external web page or app to complete the authorisation.<br>* **Refused** – Indicates the payment was refused. The reason is given in the `refusalReason` field. This is a final state. | ResultCode1 getResultCode() | setResultCode(ResultCode1 resultCode) |
| `ThreeDs2ResponseData` | [`ThreeDs2ResponseData1`](../../doc/models/three-ds-2-response-data-1.md) | Optional | Response of the 3D Secure 2 authentication. | ThreeDs2ResponseData1 getThreeDs2ResponseData() | setThreeDs2ResponseData(ThreeDs2ResponseData1 threeDs2ResponseData) |
| `ThreeDs2Result` | [`ThreeDs2Result1`](../../doc/models/three-ds-2-result-1.md) | Optional | Result of the 3D Secure 2 authentication. | ThreeDs2Result1 getThreeDs2Result() | setThreeDs2Result(ThreeDs2Result1 threeDs2Result) |
| `ThreeDsPaymentData` | `String` | Optional | When non-empty, contains a value that you must submit to the `/payments/details` endpoint as `paymentData`. | String getThreeDsPaymentData() | setThreeDsPaymentData(String threeDsPaymentData) |

## Example (as JSON)

```json
{
  "action": {
    "paymentData": "paymentData8",
    "paymentMethodType": "paymentMethodType8",
    "type": "type4",
    "url": "url0"
  },
  "additionalData": {
    "key0": "additionalData6"
  },
  "amount": {
    "currency": "currency2",
    "value": 110
  },
  "donationToken": "donationToken8",
  "fraudResult": {
    "accountScore": 232,
    "results": [
      {
        "accountScore": 102,
        "checkId": 246,
        "name": "name6"
      },
      {
        "accountScore": 102,
        "checkId": 246,
        "name": "name6"
      }
    ]
  }
}
```

