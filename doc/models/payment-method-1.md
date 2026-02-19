
# Payment Method 1

## Structure

`PaymentMethod1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Accel` | [`AccelInfo1`](../../doc/models/accel-info-1.md) | Optional | Details to provide if `type` is **accel**. | AccelInfo1 getAccel() | setAccel(AccelInfo1 accel) |
| `Affirm` | [`AffirmInfo1`](../../doc/models/affirm-info-1.md) | Optional | Details to provide if `type` is **affirm**. | AffirmInfo1 getAffirm() | setAffirm(AffirmInfo1 affirm) |
| `AfterpayTouch` | [`AfterpayTouchInfo1`](../../doc/models/afterpay-touch-info-1.md) | Optional | Details to provide if `type` is **afterpaytouch**. | AfterpayTouchInfo1 getAfterpayTouch() | setAfterpayTouch(AfterpayTouchInfo1 afterpayTouch) |
| `AlipayPlus` | [`AlipayPlusInfo1`](../../doc/models/alipay-plus-info-1.md) | Optional | Details to provide if `type` is **alipay_plus**. | AlipayPlusInfo1 getAlipayPlus() | setAlipayPlus(AlipayPlusInfo1 alipayPlus) |
| `Allowed` | `Boolean` | Optional | Indicates whether receiving payments is allowed. This value is set to **true** by Adyen after screening your merchant account. | Boolean getAllowed() | setAllowed(Boolean allowed) |
| `Amex` | [`AmexInfo1`](../../doc/models/amex-info-1.md) | Optional | Details to provide if `type` is **amex**. | AmexInfo1 getAmex() | setAmex(AmexInfo1 amex) |
| `ApplePay` | [`ApplePayInfo1`](../../doc/models/apple-pay-info-1.md) | Optional | Details to provide if `type` is **applepay**. | ApplePayInfo1 getApplePay() | setApplePay(ApplePayInfo1 applePay) |
| `Bcmc` | [`BcmcInfo1`](../../doc/models/bcmc-info-1.md) | Optional | Details to provide if `type` is **bcmc** (Bancontact). | BcmcInfo1 getBcmc() | setBcmc(BcmcInfo1 bcmc) |
| `BusinessLineId` | `String` | Optional | The unique identifier of the business line. Required if you are a [platform model](https://docs.adyen.com/platforms). | String getBusinessLineId() | setBusinessLineId(String businessLineId) |
| `CartesBancaires` | [`CartesBancairesInfo1`](../../doc/models/cartes-bancaires-info-1.md) | Optional | Details to provide if `type` is **cartebancaire**. | CartesBancairesInfo1 getCartesBancaires() | setCartesBancaires(CartesBancairesInfo1 cartesBancaires) |
| `Clearpay` | [`ClearpayInfo1`](../../doc/models/clearpay-info-1.md) | Optional | Details to provide if `type` is **clearpay**. | ClearpayInfo1 getClearpay() | setClearpay(ClearpayInfo1 clearpay) |
| `Countries` | `List<String>` | Optional | The list of countries where a payment method is available. By default, all countries supported by the payment method. | List<String> getCountries() | setCountries(List<String> countries) |
| `Cup` | [`GenericPmWithTdiInfo1`](../../doc/models/generic-pm-with-tdi-info-1.md) | Optional | Details to provide if `type` is **cup** (China Union Pay). | GenericPmWithTdiInfo1 getCup() | setCup(GenericPmWithTdiInfo1 cup) |
| `Currencies` | `List<String>` | Optional | The list of currencies that a payment method supports. By default, all currencies supported by the payment method. | List<String> getCurrencies() | setCurrencies(List<String> currencies) |
| `CustomRoutingFlags` | `List<String>` | Optional | The list of custom routing flags to route payment to the intended acquirer. | List<String> getCustomRoutingFlags() | setCustomRoutingFlags(List<String> customRoutingFlags) |
| `Diners` | [`DinersInfo1`](../../doc/models/diners-info-1.md) | Optional | Details to provide if `type` is **diners**.<br>For merchants operating in Japan, Diners payments are processed through the JCB network. This means that you must include [JCB-specific fields](https://docs.adyen.com/api-explorer/Management/latest/post/merchants/(merchantId)/paymentMethodSettings/(paymentMethodId)#request-jcb) in this object. | DinersInfo1 getDiners() | setDiners(DinersInfo1 diners) |
| `Discover` | [`GenericPmWithTdiInfo2`](../../doc/models/generic-pm-with-tdi-info-2.md) | Optional | Details to provide if `type` is **discover**.<br>For merchants operating in Japan, request [Diners](https://docs.adyen.com/api-explorer/Management/latest/post/merchants/(merchantId)/paymentMethodSettings/(paymentMethodId)#request-diners) payment method instead. Discover is automatically requested, together with Diners. | GenericPmWithTdiInfo2 getDiscover() | setDiscover(GenericPmWithTdiInfo2 discover) |
| `EftDirectdebitCa` | [`GenericPmWithTdiInfo3`](../../doc/models/generic-pm-with-tdi-info-3.md) | Optional | Details to provide if `type` is **eft_directdebit_CA** (EFT PAD). | GenericPmWithTdiInfo3 getEftDirectdebitCa() | setEftDirectdebitCa(GenericPmWithTdiInfo3 eftDirectdebitCa) |
| `EftposAustralia` | [`GenericPmWithTdiInfo4`](../../doc/models/generic-pm-with-tdi-info-4.md) | Optional | Details to provide if `type` is **eftpos_australia**. | GenericPmWithTdiInfo4 getEftposAustralia() | setEftposAustralia(GenericPmWithTdiInfo4 eftposAustralia) |
| `Enabled` | `Boolean` | Optional | Indicates whether the payment method is enabled (**true**) or disabled (**false**). | Boolean getEnabled() | setEnabled(Boolean enabled) |
| `Girocard` | [`GenericPmWithTdiInfo5`](../../doc/models/generic-pm-with-tdi-info-5.md) | Optional | Details to provide if `type` is **girocard**. | GenericPmWithTdiInfo5 getGirocard() | setGirocard(GenericPmWithTdiInfo5 girocard) |
| `Givex` | [`GivexInfo1`](../../doc/models/givex-info-1.md) | Optional | Details to provide if `type` is **givex**. | GivexInfo1 getGivex() | setGivex(GivexInfo1 givex) |
| `GooglePay` | [`GooglePayInfo1`](../../doc/models/google-pay-info-1.md) | Optional | Details to provide if `type` is **googlepay**. | GooglePayInfo1 getGooglePay() | setGooglePay(GooglePayInfo1 googlePay) |
| `Id` | `String` | Required | The identifier of the resource. | String getId() | setId(String id) |
| `Ideal` | [`GenericPmWithTdiInfo6`](../../doc/models/generic-pm-with-tdi-info-6.md) | Optional | Details to provide if `type` is **ideal**. | GenericPmWithTdiInfo6 getIdeal() | setIdeal(GenericPmWithTdiInfo6 ideal) |
| `InteracCard` | [`GenericPmWithTdiInfo7`](../../doc/models/generic-pm-with-tdi-info-7.md) | Optional | Details to provide if `type` is **interac_card**. | GenericPmWithTdiInfo7 getInteracCard() | setInteracCard(GenericPmWithTdiInfo7 interacCard) |
| `Jcb` | [`JcbInfo1`](../../doc/models/jcb-info-1.md) | Optional | Details to provide if `type` is **jcb**.<br>For merchants operating in Japan, `midNumber`, `reuseMidNumber`, and `serviceLevel` fields are required.<br>For merchants operating outside of Japan, these fields are not required. | JcbInfo1 getJcb() | setJcb(JcbInfo1 jcb) |
| `Klarna` | [`KlarnaInfo1`](../../doc/models/klarna-info-1.md) | Optional | Details to provide if `type` is **klarna** or its variant.<br><br>You can use the following payment method `type` values for Klarna:<br><br>* **klarna**: Klarna Pay Later<br>* **klarna_account**: Klarna Pay over time<br>* **klarna_paynow**: Klarna Pay now<br>* **klarna_b2b**: [Billie via Klarna](https://docs.adyen.com/payment-methods/klarna/billie) | KlarnaInfo1 getKlarna() | setKlarna(KlarnaInfo1 klarna) |
| `Maestro` | [`GenericPmWithTdiInfo8`](../../doc/models/generic-pm-with-tdi-info-8.md) | Optional | Details to provide if `type` is **maestro**.<br>In the US, `maestro` is not supported; use `maestro_usa` instead. | GenericPmWithTdiInfo8 getMaestro() | setMaestro(GenericPmWithTdiInfo8 maestro) |
| `MaestroUsa` | [`GenericPmWithTdiInfo9`](../../doc/models/generic-pm-with-tdi-info-9.md) | Optional | Details to provide if `type` is **maestro_usa**.<br>Only for Maestro USA, otherwise use `maestro`. | GenericPmWithTdiInfo9 getMaestroUsa() | setMaestroUsa(GenericPmWithTdiInfo9 maestroUsa) |
| `Mc` | [`GenericPmWithTdiInfo10`](../../doc/models/generic-pm-with-tdi-info-10.md) | Optional | Details to provide if `type` is **mc**. | GenericPmWithTdiInfo10 getMc() | setMc(GenericPmWithTdiInfo10 mc) |
| `MealVoucherFr` | [`MealVoucherFrInfo1`](../../doc/models/meal-voucher-fr-info-1.md) | Optional | Details to provide if `type` is **mealVoucher_FR**. | MealVoucherFrInfo1 getMealVoucherFr() | setMealVoucherFr(MealVoucherFrInfo1 mealVoucherFr) |
| `Nyce` | [`NyceInfo1`](../../doc/models/nyce-info-1.md) | Optional | Details to provide if `type` is **nyce**. | NyceInfo1 getNyce() | setNyce(NyceInfo1 nyce) |
| `PaybybankPlaid` | [`PayByBankPlaidInfo1`](../../doc/models/pay-by-bank-plaid-info-1.md) | Optional | Details to provide if `type` is **paybybank_plaid**. | PayByBankPlaidInfo1 getPaybybankPlaid() | setPaybybankPlaid(PayByBankPlaidInfo1 paybybankPlaid) |
| `Payme` | [`PayMeInfo1`](../../doc/models/pay-me-info-1.md) | Optional | Details to provide if `type` is **payme**. | PayMeInfo1 getPayme() | setPayme(PayMeInfo1 payme) |
| `Paypal` | [`PayPalInfo1`](../../doc/models/pay-pal-info-1.md) | Optional | Details to provide if `type` is **paypal**. | PayPalInfo1 getPaypal() | setPaypal(PayPalInfo1 paypal) |
| `Payto` | [`PayToInfo1`](../../doc/models/pay-to-info-1.md) | Optional | Details to provide if `type` is **payto**. | PayToInfo1 getPayto() | setPayto(PayToInfo1 payto) |
| `Pulse` | [`PulseInfo1`](../../doc/models/pulse-info-1.md) | Optional | Details to provide if `type` is **pulse**. | PulseInfo1 getPulse() | setPulse(PulseInfo1 pulse) |
| `Reference` | `String` | Optional | Your reference for the payment method. Supported characters a-z, A-Z, 0-9.<br><br>**Constraints**: *Maximum Length*: `150` | String getReference() | setReference(String reference) |
| `Sepadirectdebit` | [`SepaDirectDebitInfo1`](../../doc/models/sepa-direct-debit-info-1.md) | Optional | Details to provide if `type` is **sepadirectdebit**. | SepaDirectDebitInfo1 getSepadirectdebit() | setSepadirectdebit(SepaDirectDebitInfo1 sepadirectdebit) |
| `ShopperInteraction` | `String` | Optional | The sales channel. | String getShopperInteraction() | setShopperInteraction(String shopperInteraction) |
| `Sodexo` | [`SodexoInfo1`](../../doc/models/sodexo-info-1.md) | Optional | Details to provide if `type` is **sodexo**. | SodexoInfo1 getSodexo() | setSodexo(SodexoInfo1 sodexo) |
| `Sofort` | [`SofortInfo1`](../../doc/models/sofort-info-1.md) | Optional | Sofort details. | SofortInfo1 getSofort() | setSofort(SofortInfo1 sofort) |
| `Star` | [`StarInfo1`](../../doc/models/star-info-1.md) | Optional | Details to provide if `type` is **star**. | StarInfo1 getStar() | setStar(StarInfo1 star) |
| `StoreIds` | `List<String>` | Optional | The unique identifier of the store for which to configure the payment method, if any. | List<String> getStoreIds() | setStoreIds(List<String> storeIds) |
| `Svs` | [`SvsInfo1`](../../doc/models/svs-info-1.md) | Optional | Details to provide if `type` is **svs**. | SvsInfo1 getSvs() | setSvs(SvsInfo1 svs) |
| `Swish` | [`SwishInfo1`](../../doc/models/swish-info-1.md) | Optional | Details to provide if `type` is **swish**.<br><br>- This field is required only if you have a contract with Swish. Swish handles settlement directly with you (not through Adyen).<br>- If not specified then it's assumed that you are using Adyen's contract with Swish.You don't have a direct relationship with Swish. | SwishInfo1 getSwish() | setSwish(SwishInfo1 swish) |
| `Ticket` | [`TicketInfo1`](../../doc/models/ticket-info-1.md) | Optional | Details to provide if `type` is **ticket** (Edenred Brazil). | TicketInfo1 getTicket() | setTicket(TicketInfo1 ticket) |
| `Twint` | [`TwintInfo1`](../../doc/models/twint-info-1.md) | Optional | Details to provide if `type` is **twint**. | TwintInfo1 getTwint() | setTwint(TwintInfo1 twint) |
| `Type` | `String` | Optional | Payment method [variant](https://docs.adyen.com/development-resources/paymentmethodvariant#management-api). | String getType() | setType(String type) |
| `Valuelink` | [`ValuelinkInfo1`](../../doc/models/valuelink-info-1.md) | Optional | Details to provide if `type` is **valuelink**. | ValuelinkInfo1 getValuelink() | setValuelink(ValuelinkInfo1 valuelink) |
| `VerificationStatus` | [`VerificationStatus`](../../doc/models/verification-status.md) | Optional | Payment method status. Possible values:<br><br>* **valid**<br>* **pending**<br>* **invalid**<br>* **rejected** | VerificationStatus getVerificationStatus() | setVerificationStatus(VerificationStatus verificationStatus) |
| `Vipps` | [`VippsInfo1`](../../doc/models/vipps-info-1.md) | Optional | Details to provide if `type` is **vipps**. | VippsInfo1 getVipps() | setVipps(VippsInfo1 vipps) |
| `Visa` | [`GenericPmWithTdiInfo11`](../../doc/models/generic-pm-with-tdi-info-11.md) | Optional | Details to provide if `type` is **visa**. | GenericPmWithTdiInfo11 getVisa() | setVisa(GenericPmWithTdiInfo11 visa) |
| `Wechatpay` | [`WeChatPayInfo1`](../../doc/models/we-chat-pay-info-1.md) | Optional | Details to provide if `type` is **wechatpay**. | WeChatPayInfo1 getWechatpay() | setWechatpay(WeChatPayInfo1 wechatpay) |
| `WechatpayPos` | [`WeChatPayPosInfo1`](../../doc/models/we-chat-pay-pos-info-1.md) | Optional | Details to provide if `type` is **wechatpay_pos**. | WeChatPayPosInfo1 getWechatpayPos() | setWechatpayPos(WeChatPayPosInfo1 wechatpayPos) |

## Example (as JSON)

```json
{
  "accel": {
    "processingType": "billpay",
    "transactionDescription": {
      "doingBusinessAsName": "doingBusinessAsName0",
      "type": "fixed"
    }
  },
  "affirm": {
    "pricePlan": "BRONZE",
    "supportEmail": "supportEmail2"
  },
  "afterpayTouch": {
    "supportEmail": "supportEmail8",
    "supportUrl": "supportUrl4"
  },
  "alipayPlus": {
    "settlementCurrencyCode": "settlementCurrencyCode0"
  },
  "allowed": false,
  "id": "id2"
}
```

