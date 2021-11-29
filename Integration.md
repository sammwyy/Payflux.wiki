# Integrations
Integrations are the payment methods that will be used when making a purchase.

## PayPal Integration
To integrate with PayPal, we first have to register our application in the [PayPal Developer Center](https://developer.paypal.com/developer/applications/) and obtain the Client ID and Client Secret.

Then it is enough to pass both values in the constructor of the library in the following way:
```javascript
const payflux = new Payflux({
  paypal: {
    client_id: "...",
    client_secret: "..",
    mode: 'sandbox',
  },
});
```
**Note:** The mode variable must be set to "sandbox" if it is in a development environment or "live" if the application is running in production.