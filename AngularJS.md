# linkID AngularJS directive

## What it does: 
The directive handles the role of 'browser, app' in this sequence diagram.
![](https://github.com/link-nv/linkid-sdk/raw/master/images/linkid-sync.png)
More info about the diagram can be found here:
[linkID sdk / Authentication](https://github.com/link-nv/linkid-sdk/wiki/authentication)

## Example demo
An online demo can be found [here](https://demo.linkid.be/linkid-example-rest/).
In this example, the client side is handled by this angularJS example, 
the back-end is a REST project in java. 
The project can be found on [this github page](https://github.com/link-nv/linkid-example-rest)

## Integration

### dependencies

This angularJS directive requires 4 resources to work:

* First of all, AngularJS (duh), the lowest version on which it is tested is v1.2.9, the highest 1.5.0.
* `angular-resource`
* The linkIDQR directive js file
* The linkIDQR styling file

```html
	<head>
		<link rel="stylesheet" href="//service.linkid.be/linkid-static/js/linkIDQR/angular-1.2.9/linkid-qr-1.0.0.css">
	<head>
	<body>
		...
		<script src="angular.js"></script>
		<script src="angular-resource.js"></script>
		<script src="//service.linkid.be/linkid-static/js/linkIDQR/angular-1.2.9/ng-linkid-qr-1.0.0.js"></script>
```

Don't forget to add the linkIDQR module dependency to your app.js.

    angular.module('app', ['ng-linkIDQR']);

### Required Arguments

**The directive requires 3 arguments**

* the first is the `initHref` which is a `String` containing the REST url to start a new linkID authentication/payment and which returns a JSON object containing the `sessionId` and `qrCodeInfo` returned by the linkID servers.
* The `pollHref` is a `String` containing the REST url to poll an existing linkID authentication/payment and returning its current state, the directive automatically adds a query parameter with the `sessionId` returned by the `initHref` call. The query parameter is called `sessionId`. The state should be a JSON object containing the fields of a `LinkIDAuthPollResponse` object.
* You can pass a `function` as argument to the `onSuccess` which will be executed upon a successful authentication/payment.

```html
    <div linkid-qr 
         init-href="${restPath}/linkid/start"
         poll-href="${restPath}/linkid/poll"
         on-success="loginSucceeded()"></div>
```

### optional parameters

**other linkID authentication states:**
* `onFailed` | `function` | _This function will be executed when the authentication/payment failed_
* `onExpired` | `function` | _This function will be executed when the authentication/payment expires(default 15min)_
* `onRetrieved` | `function` | _This function will be executed when the user has scanned the linkID QR-code and the session is retrieved_
* `onPayment` | `function` | _This function will be executed when the linkID payment is payed_
* `onPaymentFailed` | `function` | _This function will be executed when the linkID payment has failed_

All of the authentication state functions have an optional parameter called state  
eg. `on-success="loginSucceeded(state)"`, in which the returned authentication/payment object is passed through. This could be useful for custom error messages if the authentication/payment failed. Using this object to pass other authentication/payment information is not recommended.

**other optional attributes include:**
* `displayDownloadButtons` | `boolean` | _displays download buttons for the linkID app_
* `initData` | `object` | _The object's fields and values will be appended to the `initHref` URL as a series of additional query parameters. This way you can give more context to your server when starting an authentication session._
* `onQR` | `function` | _This function will be executed when the linkID QR-code is retrieved_
* `loadText` | `String` | _When the session is retrieved, this text will appear_
* `autoLoad` | `boolean` | _Start the linkID authentication/payment on pageLoad_
* `startQr` | `boolean` | _Use QR-code as authentication, even on mobile_