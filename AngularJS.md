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
This angularJS directive needs 4 dependencies to work
* First of all, angularJS (duh), the lowest version on which it is tested is v1.2.9, the highest 1.5.0.
* angular-resource
* The linkIDQR directive
* For the styling it requires this css file: `linkid-qr-1.0.0.css`


     <head>
       <link rel="stylesheet" href="//service.linkid.be/linkid-static/js/linkIDQR/angular-1.2.9/linkid-qr-1.0.0.css">
     <head>
     <body>
        ...
     </body>
       <script src="<CDN>/angular.js"></script>
       <script src="<CDN>/angular-resource.js"></script>
       <script src="//service.linkid.be/linkid-static/js/linkIDQR/angular-1.2.9/ng-linkid-qr-1.0.0.js"></script>


### Required Arguments

**The directive also requires 3 argument**
* the first is the `initHref` a `String` which contains the REST url to start a new linkID authentication/payment.
* The `pollHref` a `String` containing the REST url to poll an existing linkID authentication/payment and returns its current state, the directive adds a Queryparameter with the linkIDSessionID.
* the `onSuccess` argument demands a `function` which will be executed on a successful authentication/payment.

### integration example

The name of the directive is linkidQr, so integration "goes a little something like this" (trademark runDMC):
`<whatever data-linkid-qr></whatever>` 
Together with the required arguments: 
`<whatever data-linkid-qr data-init-href="/mypath/restv1/start" data-poll-href="/mypath/restv1/poll" data-on-success="yourSuccessFunction()"></whatever>` 
just like that (and that's the way it is).

### optional parameters

* `displayDownloadButtons` | `boolean` | _displays download buttons for the linkID app_
* `initData` | `object` | _This will be added as Queryparameter in the initHref_
* `onQR` | `function` | _This function will be executed when the linkID QR-code is retreived_

**linkID authenticationStates:**
* `onFailed` | `function` | _This function will be executed when the authentication/payment failed_
* `onFaionExpiredled` | `function` | _This function will be executed when the authentication/payment expires(default 15min)_
* `onPaymentAdd` | `function` | _This function will be executed when a user wants to add a new payment card to his linkID account in his browser_
* `onRetrieved` | `function` | _This function will be executed when the user has scanned the linkID QR-code and the session is retreived_
* `onPayment` | `function` | _This function will be executed when the linkID payment is payed_
* `onPaymentFailed` | `function` | _This function will be executed when the linkID payment has failed_

* `loadText` | `String` | _When the session is retreived, this text will appear_
* `autoLoad` | `boolean` | _Start the linkID authentication/payment on pageLoad_
* `continueInBrowserInfo` | `String` | _This text will be displayed when a payment method is added in browser_