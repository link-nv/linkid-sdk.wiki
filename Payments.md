To use linkID payments, the process is similar to a normal authentication. A payment context is piggybacked in the SAML v2.0 authentication request you send out. Check out the server side document of the [Java SDK](https://github.com/link-nv/linkid-sdk/wiki/Server-side-Java) or the [.NET SDK](https://github.com/link-nv/linkid-sdk/wiki/Server-side-.NET) to know how.

### Payment context

In the payment context, you can specify the following:

* **Amount** amount to pay, expressed in cents so amount of 100 == 1 EUR
* **Currency** currency to pay in, only EUR is supported for now
* **Payment description**  linkID will allways first show a default, non modifiable payment description in the mobile app. This to ensure that the web application cannot by accident show a wrong payment amount to the user. The optional payment description can be used to add some extra meaningful context to the payment transaction. This is optional.
* **Order reference** An order reference which will be used in payment status updates sent from linkID to your webapp. This is optional, if not specified linkID will generate a UUID one for you. The order reference is returned in the PaymentResponse piggybacked on the returned SAML v2.0 authentication response
* **Payment profile** within the payment configuration in linkID and DocData for your application, you can define multiple payment profiles. These allows for specifying that for example for a certain transaction only credit cards are allowed to be used. This is optional.
* **Payment validation time** payment validation time is the time linkID will wait for validation of the payment transaction.
* **Show add payment link** If the user does not have a payment card linked to his linkID account, you can allow linkID to show an add payment method option in the linkID mobile client. If the user selects this, a linkID that will open a popup window will be shown in the iframe of the linkID QR code. You can disable this behaviour with the show add payment link flag. Default is true
* **Allow deferred pay** An alternative to the situation where a linkID user does not yet have a payment card linked to his linkID account is allowing the user to pay for it later. He will be sent an e-mail where he can then complete the payment transaction. The payment response returned to your webapp will then have the status DEFERRED. Default is false

### Payment validation time

Depending on the type of payment method, validation of the payment transaction can take more time than you want. Depending on your needs you can optionally make linkID wait a bit longer or not wait at all. By default linkID waits 5 seconds.

Either way, when linkID receives a notification that the payment transaction has been validated, it can inform your webapp of this. For this we will need to know where we can do this. Consult a linkID guy to configure this for your app.

We will notify you via a simple HTTP GET as follows
```
https://your.host.com/site/paymentUpdate?orderRef=132456-78996-4563-45636
```
You then need to request detailed payment information for that transaction using the linkID payment web service.

Check out following examples for more detail:
* [Java example](https://github.com/link-nv/linkid-sdk/blob/master/examples/example-mobile/src/main/java/net/link/safeonline/sdk/example/mobile/PaymentStateChangedServlet.java)
* [.NET example](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/PaymentStateChanged.aspx.cs)
* [PHP example](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/PaymentStateChanged.php)