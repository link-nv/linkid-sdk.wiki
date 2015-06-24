If using the iframe method for integrating with linkID does not suit your needs, you can use the web service approach. 

The web service uses SOAP and has 2 operations:

* **start** start a new linkID authentication session
* **poll** poll the linkID authentication session

## start

The start operation takes as input:

* unsigned SAML v2.0 authentication request
* optional language
* optional user agent, this is for constructing the right QR code URL. e.g. for android chrome this needs to be http://linkidmauthurl/MAUTH/2/.../eA== whilst on iOS this will be linkidmauthurl://MAUTH/2/.../eA==
* optional force registration flag
* optional attribute suggestions
* optional payment context
* optional linkID callback config
* optional linkID identity profiles

The response to this will contain:
* session ID to be used in the poll operation
* base64 encoded QR code image
* QR code URL
* authentication context being what will be shown on the client's device ( Authentication for ... )

## poll

The poll operation takes as input:

* session ID acquired in the start operation
* optional language

The response will contain:
* An authentication state enum
* An optional payment state enum
* An optional payment menu URL case the linkID user has chosen add a new payment method
* The SAML v2.0 authentication response if the user has completed.

# Java SDK

To start, have a look at the [Web service example](https://github.com/link-nv/linkid-sdk/tree/master/examples/example-ws-username)
This is a very basic proof of concept that basically has 1 servlet which on first load will start a linkID authentication and display the QR code image and subsequent loads will poll the authentication.
Have a look at [ExampleWSServlet](https://github.com/link-nv/linkid-sdk/blob/master/examples/example-ws/src/main/java/net/link/safeonline/sdk/example/ws/ExampleWSServlet.java)

Start the linkID authentication with:
```java
LinkIDAuthnSession authnSession = LinkIDAuthWSUtils.startAuthentication( 
              config().linkID().app().name(), 
              null, null, null, Locale.ENGLISH, null, false );
``` 

Poll the linkID authentication with:
```java
LinkIDPollResponse <Response> pollResponse = LinkIDAuthWSUtils.pollAuthentication( 
              authnSession.getSessionId(), Locale.ENGLISH );
``` 

You can parse the SAML v2.0 authentication response with:
```java
LinkIDAuthnResponse response = LinkIDAuthWSUtils.parse(pollResponse.getResponse());
``` 

# PHP SDK

A very basic proof of concept example can be found [here](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/WSAuthnExample.php)

On first load of this page, it will start a linkID authentication session and display the QR code.
If you manually refresh the page after that, it will poll the linkID authentication session.

Start the linkID authentication session with
```php
    $saml2Util = new LinkIDSaml2();
    $loginConfig = new LinkIDLoginConfig($linkIDHost);
    $deviceContext = "PHP WS Example context";
    $authnRequest = $saml2Util->generateAuthnRequest($linkIDAppName, 
          $loginConfig, null, $deviceContext, null, null);

    $linkIDAuthnSession = $client->start($authnRequest);
```

Poll the linkID authentication session with
```php
$pollResponse = $client->poll($saml2Util, $linkIDAuthnSession->sessionId);
```

When successful, the **$linkIDPollResponse** will contain the [user's linkID authentication context](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/LinkIDAuthnContext.php) which contains the userId, his attributes and an optional payment response.

# .NET SDK

A very basic proof of concept example can be found [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginWS.aspx.cs)

On first load of this page, it will start a linkID authentication session and display the QR code.
If you manually refresh the page after that, it will poll the linkID authentication session.

Start the linkID authentication session with
```java
AuthnSession authnSession = WSLoginUtil.startLinkIDAuthentication(
          TestUtil.LINKID_HOST, TestUtil.wsUsername, TestUtil.wsPassword, 
          TestUtil.APP_NAME, "WS Device context", null, null, 
          TestUtil.language, null, false);  
```

Poll the linkID authentication session with
```php
PollResponse pollResponse =  WSLoginUtil.pollLinkIDAuthentication(
          TestUtil.LINKID_HOST,TestUtil.wsUsername, TestUtil.wsPassword,
          authnSession.saml2AuthUtil, authnSession.sessionId, 
          TestUtil.language);
```

When successful, the **pollResponse** will contain the [user's linkID authentication context](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/auth/AuthenticationProtocolContext.cs) which contains the userId, his attributes and an optional payment response.
