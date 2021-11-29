Integrations are the payment methods that will be used when making a purchase.

## PayPal Integration
To integrate with PayPal, we first have to register our application in the [PayPal Developer Center](https://developer.paypal.com/developer/applications/) and obtain the Client ID and Client Secret.

Then it is enough to pass both values in the constructor of the library in the following way:
```javascript
const payflux = new Payflux({
  paypal: {
    client_id: "...",
    client_secret: "..",
    mode: "sandbox",
  },
});
```
**Note:** The mode variable must be set to "sandbox" if it is in a development environment or "live" if the application is running in production.

## MercadoPago Integration
To integrate with MercadoPago, we first have to register our application in the [MercadoPago Developer Center](https://www.mercadopago.com.ar/developers/panel) and obtain the Access Token.

Then it is enough to pass value in the constructor of the library in the following way:
```javascript
const payflux = new Payflux({
  mercadopago: {
    accessToken: "...",
    mode: "sandbox",
  },
});
```
**Note:** The mode variable must be set to "sandbox" if it is in a development environment or "live" if the application is running in production.

## Stripe Integration
To integrate with Stripe, we first have to register on the [Stripe Website](https://stripe.com/) and obtain the Secret Key.

Then it is enough to pass value in the constructor of the library in the following way:
```javascript
const payflux = new Payflux({
  stripe: {
    secret_key: "...",
    methods: ["card"],
  },
});
```
**Note:** In methods you must place the list of payment methods supported by stripe.  

**Available:** acss_debit, afterpay_clearpay, alipay, bacs_debit, bancontact, boleto, card, eps, fpx, giropay, grabpay, ideal, klarna, oxxo, p24, sepa_debit, sofort, wechat_pay