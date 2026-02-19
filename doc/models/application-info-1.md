
# Application Info 1

Information about your application. For more details, see [Building Adyen solutions](https://docs.adyen.com/development-resources/building-adyen-solutions).

## Structure

`ApplicationInfo1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AdyenLibrary` | [`CommonField4`](../../doc/models/common-field-4.md) | Optional | Adyen-developed software, such as libraries and plugins, used to interact with the Adyen API. For example, Magento plugin, Java API library, etc. | CommonField4 getAdyenLibrary() | setAdyenLibrary(CommonField4 adyenLibrary) |
| `AdyenPaymentSource` | [`CommonField1`](../../doc/models/common-field-1.md) | Optional | Adyen-developed software to get payment details. For example, Checkout SDK, Secured Fields SDK, etc. | CommonField1 getAdyenPaymentSource() | setAdyenPaymentSource(CommonField1 adyenPaymentSource) |
| `ExternalPlatform` | [`ExternalPlatform2`](../../doc/models/external-platform-2.md) | Optional | Third-party developed platform used to initiate payment requests. For example, Magento, Zuora, etc. | ExternalPlatform2 getExternalPlatform() | setExternalPlatform(ExternalPlatform2 externalPlatform) |
| `MerchantApplication` | [`CommonField2`](../../doc/models/common-field-2.md) | Optional | Merchant developed software, such as cashier application, used to interact with the Adyen API. | CommonField2 getMerchantApplication() | setMerchantApplication(CommonField2 merchantApplication) |
| `MerchantDevice` | [`MerchantDevice2`](../../doc/models/merchant-device-2.md) | Optional | Merchant device information. | MerchantDevice2 getMerchantDevice() | setMerchantDevice(MerchantDevice2 merchantDevice) |
| `ShopperInteractionDevice` | [`ShopperInteractionDevice2`](../../doc/models/shopper-interaction-device-2.md) | Optional | Shopper interaction device, such as terminal, mobile device or web browser, to initiate payment requests. | ShopperInteractionDevice2 getShopperInteractionDevice() | setShopperInteractionDevice(ShopperInteractionDevice2 shopperInteractionDevice) |

## Example (as JSON)

```json
{
  "adyenLibrary": {
    "name": "name8",
    "version": "version4"
  },
  "adyenPaymentSource": {
    "name": "name2",
    "version": "version8"
  },
  "externalPlatform": {
    "integrator": "integrator0",
    "name": "name4",
    "version": "version0"
  },
  "merchantApplication": {
    "name": "name2",
    "version": "version8"
  },
  "merchantDevice": {
    "os": "os4",
    "osVersion": "osVersion6",
    "reference": "reference8"
  }
}
```

