**1.46.0**

Reports the **angular** loading context to the payment form on init (needs **@solidgate/client-sdk-loader** 1.46.0)

**1.45.0**

Fixed the **ZipCode** value of the **AdditionalFieldName** enum, which was spelled with a Cyrillic "С" and is now `zipCode`, by updating `@solidgate/client-sdk-loader` to 1.45.0

**1.44.0**

Added **blik-recurring** to the **PayableEntity** enum, the **entity** field of the **MountedMessage** event and the **name** field of the **InteractionMessage** event by updating `@solidgate/client-sdk-loader` to 1.44.0

**1.43.0**

Added `resetEnabled` to `bizumButtonParams` and `mbwayButtonParams` of the `SolidPaymentComponent` inputs by updating `@solidgate/client-sdk-loader` to 1.43.0

**1.42.0**

Added `satispayButtonParams` input and `satispayContainer` input to the `SolidPaymentComponent` to allow enabling and configuring Satispay

**1.41.0**

Added `gcashButtonParams` input and `gcashContainer` input to the `SolidPaymentComponent` to allow enabling and configuring GCash

**1.40.0**

Added `klarnaNetworkButtonParams` input and `klarnaNetworkContainer` input to the `SolidPaymentComponent` to allow enabling and configuring Klarna Network

**1.39.0**

Added **processing** event:
- Added the **processing** output to the **SolidPaymentComponent** and **SolidResignComponent**, fired once per payment when the order first enters the processing status

**1.38.0**

Added **last4** to the **card** field of **Card** event

**1.37.0**

Added **dark theme** support for the **MB Way** button:
- Added `theme` (`light` | `dark`, defaults to `light`) to the `mbwayButtonParams` input of the `SolidPaymentComponent`

**1.36.0**

Added **invoicePreview** event and **updateCheckout** method support:
- Added the **invoicePreview** output to the **SolidPaymentComponent**
- Added the **updateCheckout** method to **ClientSdkInstance**, available through the **readyPaymentInstance** output

**1.35.0**

Added `walletCardType` to the `SolidPaymentComponent` input properties. Apple Pay and Google Pay report the payer's card funding type before the charge, and the callback receives `(data, pauseUntil)` - call `pauseUntil` to hold the wallet flow while an update intent method resolves. Also exposes `totalPriceStatus` in `googlePayButtonParams`, required when the intent is updated inside the event.

**1.34.0**

Added `clickToPayButtonParams` input to the `SolidPaymentComponent` to allow enabling and configuring Click to Pay.

**1.33.0**

Added `upiButtonParams` input and `upiContainer` input to the `SolidPaymentComponent` to allow enabling and configuring UPI

**1.32.0**

Added **reset mode** support for APM buttons:
- Added `ResetRequested` to the `InteractionType` enum (emitted via the existing `interaction` event)
- Added `resetEnabled` flag to `pixButtonParams`, `pixQrButtonParams`, `pixAutomaticoButtonParams`, and `blikButtonParams` inputs of the `SolidPaymentComponent`

**1.31.0**

Added `pixAutomaticoButtonParams` and `pixAutomaticoContainer` to the `SolidPaymentComponent` to allow enabling and configuring Pix Automático

**1.30.0**

Added `cashAppButtonParams` and `cashAppContainer` to the `Payment` component input properties to allow to enable and configure the CashApp

**1.29.0**

Added **cardHolderPlaceholder** and **cardHolderLabel** to the **formParams** of **InitConfig** interface

**1.28.0**

Fixed buttons visibility `enabled` type for **applePayButtonParams**, **paypalButtonParams** and **card** form

**1.27.0**

Added `pixQrButtonParams` and `pixQrContainer` to the `Payment` component input properties to allow to enable and configure the Pix QR

**1.25.0**

Added `mbwayButtonParams` and `mbwayContainer` to the `Payment` component input properties to allow to enable and configure the Mbway

**1.24.0**

Added `blikButtonParams` and `blikContainer` to the `Payment` component input properties to allow to enable and configure the Blik

**1.23.0**

Added **pageClose** type to the **InteractionType** enum

**1.22.0**

Added `bizumButtonParams` and `bizumContainer` to the `Payment` component input properties to allow to enable and configure the Bizum

**1.21.0**

Added `pixButtonParams` and `pixContainer` to the `Payment` component input properties to allow to enable and configure the Pix button.

**1.20.0**

Added **cardCategory** to the **card** field of **Card** event

**1.19.0**

Added **pix** to the **name** field of **MountedMessage** event and to the **PayableEntity** enum

**1.18.0**

Added **pix** to the **name** field of **InteractionMessage** event

**1.17.0**

Added **binCountry** to the **card** field of **Card** event

**1.16.2**

Added **applyCoupon** type declaration to **ClientSdkInstance** interface

**1.16.1**

Added check for `window` existence, before using it, for SSR compatibility

**1.16.0**

Added the ability to override the **SDK** script `src` via `SdkLoader.load(url)` call.

**1.15.0**

Added **descriptor** to the **order** field of **Success** and **Fail** events

**1.14.1**

Update README.md

**1.14.0**

Added new fields to the `Card` event: `bin`, `cardType`, `bank`

**1.13.0**

Added `Paypal` to the `Payment` `formParams.cardBrands` component props to enable the PayPal icon to be displayed among the supported card brands on the Payment Form

Added `CardBrandIconStyle` to `appearance` of the `Resign` component to allow card brand icon customization on the Resign form

**1.12.0**

Added **priceBreakdown.taxRate** float to **PaymentDetails** event

**1.11.0**

**ApplePay** js integration (see [ApplePay](https://docs.solidgate.com/payments/integrate/payment-form/apple-pay/))

**PaymentDetails** event (see [PaymentDetails](https://docs.solidgate.com/payments/integrate/payment-form/form-events/#payment-details))

**1.10.0**

Added PayPal support to the Payment Form

- Added `paypalButtonParams` and `paypalContainer` to the `Payment` component input properties to allow to enable and configure the PayPal button. See more: https://docs.solidgate.com/payments/integrate/payment-form/paypal-button/
- Extend an existing SDK events with the `paypal` entity: `mounted`, `success`, `fail`, `submit`, `interaction`;
- Extended `orderStatus` with `entity: PayableEntity` and added the `APMOrderStatus` interface to the order status event's `response` property.
- Added the `APMOrderStatus` interface corresponding to APM payments. For more information, see: https://api-docs.solidgate.com/#tag/Alternative-payment-methods/operation/webhook-apm-order-status

***

**1.9.1**

Update Order Status error interface:
- `error.message: string` -> `error.messages: string[]`

***

**1.9.0**

Update minimal versions of peer dependencies
- `@angular/core` to `13` and higher
- `@angular/common` to `13` and higher

***

**1.8.0**

Added `resignInitFailed` event to Resign component to allow handling the case when the resign form initialization failed

***

**1.7.0**

Added new card brands to `formParams.cardBrands` parameter of the `<ngx-solid-payment />`:

- Rupay
- BC Card
- UnionPay
- Dankort
- GPN Card
- Troy
- Thai Payment Network
- MADA
- Bancontact
- Interac
- Bajaj

***

**1.6.0**

- Added resign form
- Updated Payment Form SDK interfaces: update method, resign method, events

***

**1.5.2**

Added labels, placeholders types, fixed error type

***

**1.5.1**

Moved mirror repository to github, fix README.MD link to new documentation

***

**1.5.0**

Reinit form in case of init parameters change

***

**1.4.0**

Added  **Cartes Bancaires** card brand support

***

**1.3.0**

Added **formParams.buttonType** config param

You may use it to set **continue** button type
```typescript
import { FormButtonType } from '@solidgate/angular-sdk'

initConfig.formParams.buttonType = FormButtonType.Continue
```

***

**1.2.0**

Added **formParams.autoFocus** config param

***

**1.1.2**

Added license

***

**1.1.0**

- Added **AdditionalFields** enum
- Fixed types which controlling labels visibility (like **initConfig.formParams.cardNumberLabel**)
- Deprecated **initConfig.allowedAdditionalFields** usage
- Added **CardMessage** event

```angular2html
<ngx-solid-payment
    [merchantData]="merchantData"
    (card)="doSomethingWithCardInfo($event)"
    width="100%"
></ngx-solid-payment>
```
