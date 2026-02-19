
# Account Info 1

Shopper account information for 3D Secure 2.

> For 3D Secure 2 transactions, we recommend that you include this object to increase the chances of achieving a frictionless flow.

## Structure

`AccountInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountAgeIndicator` | [`AccountAgeIndicator`](../../doc/models/account-age-indicator.md) | Optional | Indicator for the length of time since this shopper account was created in the merchant's environment.<br>Allowed values:<br><br>* notApplicable<br>* thisTransaction<br>* lessThan30Days<br>* from30To60Days<br>* moreThan60Days | AccountAgeIndicator getAccountAgeIndicator() | setAccountAgeIndicator(AccountAgeIndicator accountAgeIndicator) |
| `AccountChangeDate` | `LocalDateTime` | Optional | Date when the shopper's account was last changed. | LocalDateTime getAccountChangeDate() | setAccountChangeDate(LocalDateTime accountChangeDate) |
| `AccountChangeIndicator` | [`AccountChangeIndicator`](../../doc/models/account-change-indicator.md) | Optional | Indicator for the length of time since the shopper's account was last updated.<br>Allowed values:<br><br>* thisTransaction<br>* lessThan30Days<br>* from30To60Days<br>* moreThan60Days | AccountChangeIndicator getAccountChangeIndicator() | setAccountChangeIndicator(AccountChangeIndicator accountChangeIndicator) |
| `AccountCreationDate` | `LocalDateTime` | Optional | Date when the shopper's account was created. | LocalDateTime getAccountCreationDate() | setAccountCreationDate(LocalDateTime accountCreationDate) |
| `AccountType` | [`AccountType`](../../doc/models/account-type.md) | Optional | Indicates the type of account. For example, for a multi-account card product.<br>Allowed values:<br><br>* notApplicable<br>* credit<br>* debit | AccountType getAccountType() | setAccountType(AccountType accountType) |
| `AddCardAttemptsDay` | `Integer` | Optional | Number of attempts the shopper tried to add a card to their account in the last day. | Integer getAddCardAttemptsDay() | setAddCardAttemptsDay(Integer addCardAttemptsDay) |
| `DeliveryAddressUsageDate` | `LocalDateTime` | Optional | Date the selected delivery address was first used. | LocalDateTime getDeliveryAddressUsageDate() | setDeliveryAddressUsageDate(LocalDateTime deliveryAddressUsageDate) |
| `DeliveryAddressUsageIndicator` | [`DeliveryAddressUsageIndicator`](../../doc/models/delivery-address-usage-indicator.md) | Optional | Indicator for the length of time since this delivery address was first used.<br>Allowed values:<br><br>* thisTransaction<br>* lessThan30Days<br>* from30To60Days<br>* moreThan60Days | DeliveryAddressUsageIndicator getDeliveryAddressUsageIndicator() | setDeliveryAddressUsageIndicator(DeliveryAddressUsageIndicator deliveryAddressUsageIndicator) |
| `HomePhone` | `String` | Optional | Shopper's home phone number (including the country code). | String getHomePhone() | setHomePhone(String homePhone) |
| `MobilePhone` | `String` | Optional | Shopper's mobile phone number (including the country code). | String getMobilePhone() | setMobilePhone(String mobilePhone) |
| `PasswordChangeDate` | `LocalDateTime` | Optional | Date when the shopper last changed their password. | LocalDateTime getPasswordChangeDate() | setPasswordChangeDate(LocalDateTime passwordChangeDate) |
| `PasswordChangeIndicator` | [`PasswordChangeIndicator`](../../doc/models/password-change-indicator.md) | Optional | Indicator when the shopper has changed their password.<br>Allowed values:<br><br>* notApplicable<br>* thisTransaction<br>* lessThan30Days<br>* from30To60Days<br>* moreThan60Days | PasswordChangeIndicator getPasswordChangeIndicator() | setPasswordChangeIndicator(PasswordChangeIndicator passwordChangeIndicator) |
| `PastTransactionsDay` | `Integer` | Optional | Number of all transactions (successful and abandoned) from this shopper in the past 24 hours. | Integer getPastTransactionsDay() | setPastTransactionsDay(Integer pastTransactionsDay) |
| `PastTransactionsYear` | `Integer` | Optional | Number of all transactions (successful and abandoned) from this shopper in the past year. | Integer getPastTransactionsYear() | setPastTransactionsYear(Integer pastTransactionsYear) |
| `PaymentAccountAge` | `LocalDateTime` | Optional | Date this payment method was added to the shopper's account. | LocalDateTime getPaymentAccountAge() | setPaymentAccountAge(LocalDateTime paymentAccountAge) |
| `PaymentAccountIndicator` | [`PaymentAccountIndicator`](../../doc/models/payment-account-indicator.md) | Optional | Indicator for the length of time since this payment method was added to this shopper's account.<br>Allowed values:<br><br>* notApplicable<br>* thisTransaction<br>* lessThan30Days<br>* from30To60Days<br>* moreThan60Days | PaymentAccountIndicator getPaymentAccountIndicator() | setPaymentAccountIndicator(PaymentAccountIndicator paymentAccountIndicator) |
| `PurchasesLast6Months` | `Integer` | Optional | Number of successful purchases in the last six months. | Integer getPurchasesLast6Months() | setPurchasesLast6Months(Integer purchasesLast6Months) |
| `SuspiciousActivity` | `Boolean` | Optional | Whether suspicious activity was recorded on this account. | Boolean getSuspiciousActivity() | setSuspiciousActivity(Boolean suspiciousActivity) |
| `WorkPhone` | `String` | Optional | Shopper's work phone number (including the country code). | String getWorkPhone() | setWorkPhone(String workPhone) |

## Example (as JSON)

```json
{
  "accountAgeIndicator": "lessThan30Days",
  "accountChangeDate": "2016-03-13T12:52:32.123Z",
  "accountChangeIndicator": "thisTransaction",
  "accountCreationDate": "2016-03-13T12:52:32.123Z",
  "accountType": "debit"
}
```

