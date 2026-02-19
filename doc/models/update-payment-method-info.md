
# Update Payment Method Info

## Structure

`UpdatePaymentMethodInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Accel` | [`AccelInfo1`](../../doc/models/accel-info-1.md) | Optional | Details to provide if `type` is **accel**. | AccelInfo1 getAccel() | setAccel(AccelInfo1 accel) |
| `Bcmc` | [`BcmcInfo1`](../../doc/models/bcmc-info-1.md) | Optional | Details to provide if `type` is **bcmc** (Bancontact). | BcmcInfo1 getBcmc() | setBcmc(BcmcInfo1 bcmc) |
| `CartesBancaires` | [`CartesBancairesInfo1`](../../doc/models/cartes-bancaires-info-1.md) | Optional | Details to provide if `type` is **cartebancaire**. | CartesBancairesInfo1 getCartesBancaires() | setCartesBancaires(CartesBancairesInfo1 cartesBancaires) |
| `Countries` | `List<String>` | Optional | The list of countries where a payment method is available. By default, all countries supported by the payment method. | List<String> getCountries() | setCountries(List<String> countries) |
| `Cup` | [`GenericPmWithTdiInfo1`](../../doc/models/generic-pm-with-tdi-info-1.md) | Optional | Details to provide if `type` is **cup** (China Union Pay). | GenericPmWithTdiInfo1 getCup() | setCup(GenericPmWithTdiInfo1 cup) |
| `Currencies` | `List<String>` | Optional | The list of currencies that a payment method supports. By default, all currencies supported by the payment method. | List<String> getCurrencies() | setCurrencies(List<String> currencies) |
| `CustomRoutingFlags` | `List<String>` | Optional | Custom routing flags for acquirer routing. | List<String> getCustomRoutingFlags() | setCustomRoutingFlags(List<String> customRoutingFlags) |
| `Diners` | [`GenericPmWithTdiInfo24`](../../doc/models/generic-pm-with-tdi-info-24.md) | Optional | Details to provide if `type` is **diners**.<br>For merchants operating in Japan, Diners payments are processed through the JCB network. This means that you must include [JCB-specific fields](https://docs.adyen.com/api-explorer/Management/latest/post/merchants/(merchantId)/paymentMethodSettings/(paymentMethodId)#request-jcb) in this object. | GenericPmWithTdiInfo24 getDiners() | setDiners(GenericPmWithTdiInfo24 diners) |
| `Discover` | [`GenericPmWithTdiInfo2`](../../doc/models/generic-pm-with-tdi-info-2.md) | Optional | Details to provide if `type` is **discover**.<br>For merchants operating in Japan, request [Diners](https://docs.adyen.com/api-explorer/Management/latest/post/merchants/(merchantId)/paymentMethodSettings/(paymentMethodId)#request-diners) payment method instead. Discover is automatically requested, together with Diners. | GenericPmWithTdiInfo2 getDiscover() | setDiscover(GenericPmWithTdiInfo2 discover) |
| `EftDirectdebitCa` | [`GenericPmWithTdiInfo3`](../../doc/models/generic-pm-with-tdi-info-3.md) | Optional | Details to provide if `type` is **eft_directdebit_CA** (EFT PAD). | GenericPmWithTdiInfo3 getEftDirectdebitCa() | setEftDirectdebitCa(GenericPmWithTdiInfo3 eftDirectdebitCa) |
| `EftposAustralia` | [`GenericPmWithTdiInfo4`](../../doc/models/generic-pm-with-tdi-info-4.md) | Optional | Details to provide if `type` is **eftpos_australia**. | GenericPmWithTdiInfo4 getEftposAustralia() | setEftposAustralia(GenericPmWithTdiInfo4 eftposAustralia) |
| `Enabled` | `Boolean` | Optional | Indicates whether the payment method is enabled (**true**) or disabled (**false**). | Boolean getEnabled() | setEnabled(Boolean enabled) |
| `Girocard` | [`GenericPmWithTdiInfo5`](../../doc/models/generic-pm-with-tdi-info-5.md) | Optional | Details to provide if `type` is **girocard**. | GenericPmWithTdiInfo5 getGirocard() | setGirocard(GenericPmWithTdiInfo5 girocard) |
| `Ideal` | [`GenericPmWithTdiInfo6`](../../doc/models/generic-pm-with-tdi-info-6.md) | Optional | Details to provide if `type` is **ideal**. | GenericPmWithTdiInfo6 getIdeal() | setIdeal(GenericPmWithTdiInfo6 ideal) |
| `InteracCard` | [`GenericPmWithTdiInfo7`](../../doc/models/generic-pm-with-tdi-info-7.md) | Optional | Details to provide if `type` is **interac_card**. | GenericPmWithTdiInfo7 getInteracCard() | setInteracCard(GenericPmWithTdiInfo7 interacCard) |
| `Jcb` | [`GenericPmWithTdiInfo31`](../../doc/models/generic-pm-with-tdi-info-31.md) | Optional | Details to provide if `type` is **jcb**.<br>For merchants operating in Japan, `midNumber`, `reuseMidNumber`, and `serviceLevel` fields are required.<br>For merchants operating outside of Japan, these fields are not required. | GenericPmWithTdiInfo31 getJcb() | setJcb(GenericPmWithTdiInfo31 jcb) |
| `Maestro` | [`GenericPmWithTdiInfo8`](../../doc/models/generic-pm-with-tdi-info-8.md) | Optional | Details to provide if `type` is **maestro**.<br>In the US, `maestro` is not supported; use `maestro_usa` instead. | GenericPmWithTdiInfo8 getMaestro() | setMaestro(GenericPmWithTdiInfo8 maestro) |
| `MaestroUsa` | [`GenericPmWithTdiInfo9`](../../doc/models/generic-pm-with-tdi-info-9.md) | Optional | Details to provide if `type` is **maestro_usa**.<br>Only for Maestro USA, otherwise use `maestro`. | GenericPmWithTdiInfo9 getMaestroUsa() | setMaestroUsa(GenericPmWithTdiInfo9 maestroUsa) |
| `Mc` | [`GenericPmWithTdiInfo10`](../../doc/models/generic-pm-with-tdi-info-10.md) | Optional | Details to provide if `type` is **mc**. | GenericPmWithTdiInfo10 getMc() | setMc(GenericPmWithTdiInfo10 mc) |
| `Nyce` | [`NyceInfo1`](../../doc/models/nyce-info-1.md) | Optional | Details to provide if `type` is **nyce**. | NyceInfo1 getNyce() | setNyce(NyceInfo1 nyce) |
| `PaybybankPlaid` | [`PayByBankPlaidInfo1`](../../doc/models/pay-by-bank-plaid-info-1.md) | Optional | Details to provide if `type` is **paybybank_plaid**. | PayByBankPlaidInfo1 getPaybybankPlaid() | setPaybybankPlaid(PayByBankPlaidInfo1 paybybankPlaid) |
| `Pulse` | [`PulseInfo1`](../../doc/models/pulse-info-1.md) | Optional | Details to provide if `type` is **pulse**. | PulseInfo1 getPulse() | setPulse(PulseInfo1 pulse) |
| `Sepadirectdebit` | [`SepaDirectDebitInfo1`](../../doc/models/sepa-direct-debit-info-1.md) | Optional | Details to provide if `type` is **sepadirectdebit**. | SepaDirectDebitInfo1 getSepadirectdebit() | setSepadirectdebit(SepaDirectDebitInfo1 sepadirectdebit) |
| `Star` | [`StarInfo1`](../../doc/models/star-info-1.md) | Optional | Details to provide if `type` is **star**. | StarInfo1 getStar() | setStar(StarInfo1 star) |
| `StoreId` | `String` | Optional | The store for this payment method | String getStoreId() | setStoreId(String storeId) |
| `StoreIds` | `List<String>` | Optional | The list of stores for this payment method | List<String> getStoreIds() | setStoreIds(List<String> storeIds) |
| `Visa` | [`GenericPmWithTdiInfo11`](../../doc/models/generic-pm-with-tdi-info-11.md) | Optional | Details to provide if `type` is **visa**. | GenericPmWithTdiInfo11 getVisa() | setVisa(GenericPmWithTdiInfo11 visa) |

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
  "bcmc": {
    "enableBcmcMobile": false
  },
  "cartesBancaires": {
    "siret": "siret8",
    "transactionDescription": {
      "doingBusinessAsName": "doingBusinessAsName0",
      "type": "fixed"
    }
  },
  "countries": [
    "countries3",
    "countries2",
    "countries1"
  ],
  "cup": {
    "transactionDescription": {
      "doingBusinessAsName": "doingBusinessAsName0",
      "type": "fixed"
    }
  }
}
```

