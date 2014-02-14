Roughly, if a user wants to authenticate using linkID on some website, the following will happen:

1. The user visiting your web application clicks on the linkID button 
1. An iframe is opened and an authentication request is sent to the linkID service
1. linkID validates this request and shows a QR code in the browser
1. The user scans that QR code with the linkID mobile app
1. The user enters his pin code in the linkID mobile app
1. linkID marks the session attached to that QR code as authenticated with that user
1. Browser which was polling linkID sees this and an authentication response containing the user's linkID identity is sent to the web application.
1. the linkID SDK validates this response and constructs an authentication context context containing the linkID user's userId, attributes, authenticated device and an optional payment response

There are 2 bindings that can be used to integrate linkID, the SAML v2.0 POST binding and a custom HAWS binding. HAWS is not a standard protocol. 

They differ in the way the authentication request is sent to linkID and how the authentication response is returned to your webapp.

### SAML v2.0 POST binding

This binding will create a SAML v2.0 authentication request, sign this request and post this request to linkID via the browser.
The SAML v2.0 authentication response that is created and signed by linkID once the user has authenticated himself, will be sent to your webapp in the same way.

### HAWS binding

This binding will create an **unsigned** SAML v2.0 authentication request, send the request to linkID via the HAWS web service. The web service is protected using WS-Security with a username token. The password is transmitted as a base64 encoded digest of the password, nonce and timestamp. 

linkID will store this authentication request and respond with a sessionId.
This sessionId will be used to redirect the browser to linkID ( in the iframe )

Once the user has authenticated himself, an **unsigned** SAML v2.0 authentication response will be created and stored by linkID associated with a new sessionId. This sessionId will be included in the redirect back to your webapp. Your webapp then fetches the authentication response using this sessionId over the HAWS web service similarly as it has pushed the authentication request.

## Payments

The integration of linkID payments works the same as the authentication process. The only thing you have to do is create a **PaymentContext** and push it to the SDK. The SDK will piggyback this payment context in the SAML v2.0 authentication request.

When the user has finished his payment, linkID will piggyback a **PaymentResponse** object in the SAML v2.0 authentication response

### Payment status update

It can take some time for your payment to be validated. Depending on your situation you can specify how long you want linkID to wait for this validation to finish in the **PaymentContext**. Once the payment has been validated, linkID will notify your webapp with a simple HTTP GET containing the orderReference of the payment. At that time you can fetch via the linkID Payment web service detailed information regarding this payment.