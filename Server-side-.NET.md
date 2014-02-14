We'll go through what you need to do on the server side to integrate with linkID here.

Remember to check out the examples for [.NET](https://github.com/link-nv/linkid-sdk/wiki/Getting-Started-with-.NET) whilst reading 

The .NET SDK dll and releases can be found [here](https://github.com/link-nv/linkid-sdk-dotnet/releases)

### Configuration

The sending of the SAML v2.0 authentication request and handling of the returned SAML v2.0 authentication response is done with the following call
```java
LoginConfig.handleLinkIDWithPOST(Request, Response, Session, SESSION_AUTH_CONTEXT, LINKID_HOST,
                APP_NAME, language, LOGINPAGE_LOCATION, KEY_APP, CERT_APP, CERT_LINKID,
                this.form1, this.SAMLRequest, this.LoginMode, this.StartPage, this.LanguageField);
```
This has to be done in the page configured on the client side by the **data-login-href** attribute as is done [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginMobile.aspx). You can find an example of this [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LinkIDLogin.aspx.cs)

**NOTE:** this example page overrides the validation of SSL certificates with
```java
ServicePointManager.ServerCertificateValidationCallback =
                new RemoteCertificateValidationCallback(WCFUtil.AnyCertificateValidationCallback);
```
Do NOT enable this if you are going to production, better don't even enable it during testing against demo.linkid.be

### HAWS

If you want to use this, so using a username,password instead of signing the authentication request, you need to add the **data-protocol=HAWS** attribute in the client side as shown [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginMobileHaws.aspx)

The sending of the authentication request and handling of the authentication response is done with the following call
```java
LoginConfig.handleLinkIDWithHAWS(Request, Response, Session, SESSION_AUTH_CONTEXT, LINKID_HOST,
                APP_NAME, language, LOGINPAGE_LOCATION, wsUsername, wsPassword);
```

This has to be done in the page configured on the client side by the **data-login-href** attribute as is done [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginMobileHaws.aspx). You can find an example of this [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LinkIDLoginHaws.aspx.cs)

### Authentication response

When the user has successfully finished the linkID login, the userId, attributes, authentication device, ... will be pushed on the http session. You can access this information using the **AuthenticationProtocolContext** class. Checkout [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoggedIn.aspx.cs) for an example


### Customize the authentication context

Customizing the authentication context to show a custom message in the user's linkID mobile client instead of the default "Authentication for " can be done as follows:
```java
Dictionary<string, string> deviceContextMap = new Dictionary<string, string>();
            deviceContextMap.Add(RequestConstants.DEVICE_CONTEXT_TITLE, "Test .NET context");
            LoginUtil.setDeviceContext(Session, deviceContextMap);
```
Do this on page load of the page with the linkID login. See [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginMobile.aspx.cs) for an example.

You can also add a map of default attribute values to the authentication context. This can be useful if you want to allow the user to provide the value of an attribute in the webapp and not on the mobile. This is what is being done in the Sign up on the linkID website. It is sometimes just handier for a user to provide this information here than on the mobile. Do so as follows

```java
// attribute suggestions
Dictionary<string, List<Object>> attributeSuggestions = new Dictionary<string, List<object>>();
attributeSuggestions.Add("test.attribute.string", new List<Object> { "test" });
attributeSuggestions.Add("test.attribute.multi.date", new List<Object> { DateTime.Now });
attributeSuggestions.Add("test.attribute.boolean", new List<Object> { true });
attributeSuggestions.Add("test.attribute.integer", new List<Object> { 69 });
attributeSuggestions.Add("test.attribute.double", new List<Object> { 3.14159 });
LoginUtil.setAttriuteSuggestions(Session, attributeSuggestions);
```

If you want to create a linkID payment, you simply set the payment context to the authentication context in a similar way as follows

```java
// payment context
LoginUtil.setPaymentContext(Session, new PaymentContext(100, Currency.EUR, "payment context", null, 
                null, 10, true, false));
```

Read more about payments [here](https://github.com/link-nv/linkid-sdk/wiki/Payments)
