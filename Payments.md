## Info

To create a linkID payment session, you have to piggyback a **LinkIDPaymentContext** on the **LinkIDAuthenticationContext** or the **LinkIDLTQRContent** .

The flow is the same as a linkID authentication session with the exception that you'll receive an asynchronous payment poke whenever the payment has been completed ( or failed ).

When polling linkID, you'll have to monitor the value of the **LinkIDPaymentState** property in the **LinkIDAuthPollResponse** for the state of the payment.

If a linkID user chooses to continue the payment in his browser ( see Configuration ), the **paymentMenuURL** will be filled in and you'll have to redirect the user to there.

## Configuration

#### LinkIDPaymentAmount

The amount to be payed. The currency can be traditional ( e.g. EUR) in which case the amount is specified in cents ( 100 == 1 EUR ) or in wallet coin type ( see [Wallets](https://github.com/link-nv/linkid-sdk/wiki/Wallets) )

#### description

An optional description regarding the content of what is being payed for. Will be displayed in the client, as in the payment confirmation e-mail and the linkID user's activity feed.

#### payment profile

For each linkID application, multiple payment profiles can be configured, e.g. for certain payments only creditcards are allowed, for others creditcards and SEPA is allowed, ... .
You can override the default payment profile with this property.

#### paymentValidationTime

Time linkID will wait for receiving an ok from a PSP asynchronously for the state of the payment. Defaults to 5 seconds. After that the LinkIDPaymentState will be WAITING_FOR_UPDATE.

#### paymentAddBrowser

Whether or not to allow to display the option in the client to add a payment method in the browser. Default is NOT_ALLOWED

#### LinkIDPaymentMandate

Whether a payment mandate should be created when this linkID payment session finishes successful. You can provide a mandate description and an optional reference for this. If no reference is specified, linkID will generate one for you.

If the mandate is created, the application can make further payments without user interaction via the linkID **mandatePayment** API call.

#### LinkIDPaymentMenu

Optional list of 4 URLs to be specified in case the user adds a creditcard to his linkID account during this payment. In that case, the user will be redirected to the PSP payment menu page which when finished will redirect him to one of these 4 pages, depending on the result (success, canceled, pending, error)

#### allowPartial

Allow partial payments, this flag does not make sense if you allow normal payment methods.

#### onlyWallets

Only allow linkID wallets for this payment.


## Notifications

When a PSP has an update for a certain payment order, you can get a notification via the LinkIDNoticicationTopic **urn:net:lin-k:linkid:topic:payment:update**  
[Have a look here for more info](https://github.com/link-nv/linkid-sdk/wiki/Notifications)