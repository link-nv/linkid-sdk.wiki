linkID provides the ability for you to push a payment context to linkID, which it will store and return you a QR code. You can then use this QR code and send it to your customers via alternative channels like e-mail, ... 
You can specify if that QR code can be reused multiple times.

Every time somebody then makes a payment via linkID with this QR code, linkID can immediately notify you that a payment has been made, or you can fetch all payments that have occurred whenever you like.

## Configuration
The payment context you push to linkID has the same options as mentioned in the [Payments](https://github.com/link-nv/linkid-sdk/wiki/Payments) section. Off course do not all options apply here such as the show add payment method link and validation time.

Besides that you have the option to specify of the long term QR is **one time use** only or not.

You can also set an expiry date or and expiry duration. Specifying both makes no sense but if you do so the expiry date will be used.

What is returned is Long term QR session containing the
* order reference you specified in the payment context ( or one linkID generates if you do not as explained in the [Payments](https://github.com/link-nv/linkid-sdk/wiki/Payments) section)
* the QR code in PNG format
* the contents of the QR code if that suits you better and you want to create the QR code image yourself.

## Notifications
If you wish, you can make linkID notify you immediately if someone has used your long term QR.
The notification is similar as the notification you can get in a normal linkID payment

```
https://your.host.com/site/ltqrUpdate?orderRef=132456-78996-4563-45636&clientSessionId=ABF094B4-8C72-47E2-9C2B-0FAA8B1B33B
```

The client sessionId is the unique ID of the payment session that has just occurred.
When you receive this update, you can pull the payment details using the long term QR web service.

## Web service

The long term QR web service has 4 operations

1. **push** i.e. create a long term QR code
1. **change** i.e. change an existing long term QR code
1. **pull** i.e. fetch payment details for a specified long term QR code. You can fetch a specific client sessionId, multiple client sessionIds, all client sessionIds for a specific order reference, or just all client sessionIds for all order references.
1. **remove** i.e. remove a long term QR code and all possible made client sessions attached to it

The pull operation will return you a list of **LTQRClientSession**s.
They will contain:
* The long term QR order reference
* The client session ID
* The linkID user ID
* The date the session was created
* The payment state which will be **PAYED**, **STARTED** or **FAILED**

As linkID needs to know who is trying to push, pull or remove, this web service needs to be authenticated.
This can be done using WS-Security with a X509Token or WS-Security with a username token.
You'll need to inform a member of the linkID team which one so we can setup everything. Our SDKs support both off course.

## Java SDK

The source code of the web service client can be found [here](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk-ws/src/main/java/net/link/safeonline/sdk/ws/ltqr/LTQRServiceClientImpl.java
)

You notice 2 constructors, one for the username token, one for the x509 token. The rest should be self explanatory.

## .NET SDK

The source code of the web service client can be found [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/ws/ltqr/LTQRClientImpl.cs)

You notice 2 constructors, one for the username token, one for the x509 token. The rest should be self explanatory.

You can create a long term session for 20EUR in linkID as follows
```java
LTQRClient client = new LTQRClientImpl(wsLocation, wsUsername, wsPassword);

PaymentContext paymentContext = new PaymentContext(20000, Currency.EUR, "Custom payment context", orderReference, null, 10, false, true);
DateTime expiryDate = DateTime.Now.AddMonths(3);

LTQRSession session = client.push(paymentContext, false, expiryDate, null);
```
You can find an example on its usage [in a simple unit test](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet-test/src/test/cs/TestLTQRClient.cs)

An example on how to deal with notifications from linkID can be found [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LTQRNotification.aspx.cs)

## PHP SDK

The source code of the web service client can be found [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/LinkIDLTQRClient.php)

Check out [this example](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/ws/LTQRWSExample.php) on how to use it.

An example on how to deal with notifications from linkID can be found [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LTQRNotification.php)
