We'll go through what you need to do on the server side to integrate with linkID here.

Remember to check out the examples for [.PHP](https://github.com/link-nv/linkid-sdk/wiki/Getting-Started-with-PHP) whilst reading.

The PHP SDK and releases can be found [here](https://github.com/link-nv/linkid-sdk-php/releases)

### Configuration
The sending of the SAML v2.0 authentication request and handling of the returned SAML v2.0 authentication response is done with the following call
```java
handleLinkID($authnContextParam, $linkIDHost, $linkIDAppName, $linkIDLanguage, 
             $loginPage, $linkIDWSUsername, $linkIDWSPassword);
```

This has to be done in the page configured on the client side by the **data-login-href** attribute as is done [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LoginMobile.php). You can find an example of this [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LinkIDLogin.php)
Most of the variables have been defined [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/ExampleConfig.php). This for re-used in the [web service client examples](https://github.com/link-nv/linkid-sdk-php/tree/master/linkid-sdk-php/examples/ws)

### Authentication response

When the user has successfully finished the linkID login, the userId, attributes, authentication device, ... will be pushed on the http session. You can access this information using the **LinkIDAuthnContext.php** class. Checkout [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LoggedIn.php) for an example

### Customize the authentication context

Customizing the authentication context to show a custom message in the user's linkID mobile client instead of the default "Authentication for " can be done as follows:
```java
setLinkIDContext("PHP Example context");
```
Do this on page load of the page with the linkID login. See [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LoginMobile.php) for an example.

You can also add a map of default attribute values to the authentication context. This can be useful if you want to allow the user to provide the value of an attribute in the webapp and not on the mobile. This is what is being done in the Sign up on the linkID website. It is sometimes just handier for a user to provide this information here than on the mobile. Do so as follows

```java
$attributeSuggestions = array("profile.familyName" => "Test", 
                              "profile.givenName" => "Mister", 
                              "profile.dob" => new DateTime() );
setLinkIDAttributeSuggestions($attributeSuggestions);
```

If you want to create a linkID payment, you simply set the payment context to the authentication context in a similar way as follows

```java
$paymentContext = new LinkIDPaymentContext(500, "PHP Payment description");
setLinkIDPaymentContext($paymentContext);
```

Read more about payments [here](https://github.com/link-nv/linkid-sdk/wiki/Payments)



