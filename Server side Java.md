We'll go through what you need to do on the server side to integrate with linkID here.

Remember to check out the examples for [Java](https://github.com/link-nv/linkid-sdk/wiki/Getting-Started-with--Java) whilst reading 

The Java SDK artifacts are available from our [maven repository](http://repo.linkid.be/).
Add following dependencies to your project:

 ```xml
<dependency>
    <groupId>net.lin-k.linkid.client.sdk</groupId>
	<artifactId>linkid-sdk</artifactId>
    <version>2.42</version>
</dependency>
<dependency>
    <groupId>net.lin-k.linkid.client.sdk</groupId>
	<artifactId>linkid-sdk-saml2</artifactId>
    <version>2.42</version>
</dependency>
 ```

If you are not a big fan of maven and use ant or your own fancy build tool, you can find those jar files directly [from here](http://repo.linkid.be/releases/net/lin-k/linkid/client/sdk/).

### Configuration

The **SDKConfigFilter** filter provides all the magic of loading the key provider to load your keystore, and other linkID configuration.

 ```xml
    <filter>
        <filter-name>ConfigFilter</filter-name>
        <filter-class>net.link.safeonline.sdk.configuration.SDKConfigFilter</filter-class>
    </filter>

    <filter-mapping>
        <filter-name>ConfigFilter</filter-name>
        <url-pattern>/*</url-pattern>

        <dispatcher>REQUEST</dispatcher>
        <dispatcher>ERROR</dispatcher>
    </filter-mapping>
 ```



The name of your web application as configured in linkID, the linkID base path, the landing path the SDK needs to redirect when finished and the key provider to be used to load in your keystore need to be specified as context parameters in your web.xml or can alternatively be specified in a linkID.xml configuration file available to the classpath. Or you can use both if you feel like it.

**Using web.xml**

 ```xml
    <context-param>
        <param-name>web.appBase</param-name>
        <param-value>{your-host-over-http}/</param-value>
    </context-param>
    <context-param>
        <param-name>web.appConfidentialBase</param-name>
        <param-value>${your-host-over-https}/</param-value>
    </context-param>
    <context-param>
        <param-name>web.linkIDBase</param-name>
        <param-value>https://demo.linkid.be</param-value>
    </context-param>
    <context-param>
        <param-name>linkID.app.name</param-name>
        <param-value>example-mobile</param-value>
    </context-param>
    <context-param>
        <param-name>linkID.app.keyProvider</param-name>
        <param-value>class://example-mobile:secret:secret@net.link.safeonline.sdk.example.mobile.ExampleMobileKeyProviderService</param-value>
    </context-param>
    <context-param>
        <param-name>web.landingPath</param-name>
        <param-value>/login</param-value>
    </context-param>
 ```

**Using linkID.xml**

 ```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?><!DOCTYPE properties SYSTEM "http://java.sun.com/dtd/properties.dtd">

<properties>
    <entry key="linkID.app.name">example-mobile</entry>
    <entry key="linkID.app.keyProvider">class://example-mobile:secret:secret@net.link.safeonline.sdk.example.mobile.ExampleMobileKeyProviderService</entry>
    <entry key="web.landingPath">/login</entry>
    <entry key="web.appBase">${your-host-over-http}/</entry>
    <entry key="web.appConfidentialBase">${your-host-over-https}/</entry>
    <entry key="web.linkIDBase">https://demo.linkid.be</entry>
</properties>

 ```

If you are using the **HAWS** binding where the authentication request will not be signed and a WS-Security username token will be used to authenticate the web service call. The **linkID.app.keyProvider** configuration param needs to be replaced by **linkID.app.username** and **linkID.app.password** as shown below.

 ```xml
...
    <context-param>
        <param-name>linkID.app.username</param-name>
        <param-value>demo-test</param-value>
    </context-param>
    <context-param>
        <param-name>linkID.app.password</param-name>
        <param-value>08427E9F-6355-4DE4-B992-B1AB93CEE9D4</param-value>
    </context-param>
...
 ```

In the [client side](https://github.com/link-nv/linkid-sdk/wiki/Client-side) part of the linkID integration we mentioned the **data-login-href** attribute that needs to point at the servlet that creates the SAML v2.0 authentication request and sends it to linkID. The servlet **InitiateLoginServlet** provided by SDK does just this. Add this to your web.xml as follows

 ```xml
     <servlet>
        <servlet-name>InitiateLoginServlet</servlet-name>
        <servlet-class>net.link.safeonline.sdk.example.mobile.username.ExampleMobileLoginServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>InitiateLoginServlet</servlet-name>
        <url-pattern>/startlogin</url-pattern>
    </servlet-mapping>
 ```

The **web.landingPath** in your configuration represents the path of the servlet that will handle the returned SAML v2.0 authentication response ( or redirect with sessionId if using HAWS ). The servlet **LoginServlet** provided by the SDK does this out of the box and will automatically redirect to the location specified by the **data-completion-href** attribute configured on the client side. Add this to your web.xml as follows

 ```xml
    <servlet>
        <servlet-name>AuthLoginServlet</servlet-name>
        <servlet-class>net.link.safeonline.sdk.auth.servlet.LoginServlet</servlet-class>
        <init-param>
            <param-name>ErrorPage</param-name>
            <param-value>error</param-value>
        </init-param>
    </servlet>
    <servlet-mapping>
        <servlet-name>AuthLoginServlet</servlet-name>
        <url-pattern>/login</url-pattern>
    </servlet-mapping>
 ```

### Authentication response

When the user has successfully finished the linkID login, the userId, attributes, authentication device, ... will be pushed on the http session. You can access this information using the [LoginManager class](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk/src/main/java/net/link/safeonline/sdk/auth/filter/LoginManager.java)

### Customize the authentication context

Customizing the authentication context to show a custom message in the user's linkID mobile client instead of the default "Authentication for <application>", you can override the **InitiateLoginServlet** and override the **configureAuthenticationContext** method and add:

```java
authenticationContext.getDeviceContext().put( DeviceContextConstants.CONTEXT_TITLE, 
    "Some custom login context" );
```

 See [here](https://github.com/link-nv/linkid-sdk/blob/master/examples/example-mobile/src/main/java/net/link/safeonline/sdk/example/mobile/ExampleMobileLoginServlet.java) for an example how.

You can also add a map of default attribute values to the authentication context. This can be useful if you want to allow the user to provide the value of an attribute in the webapp and not on the mobile.
This is what is being done in the [Sign up](https://service.linkid.be/linkid-mobile/#/dashboard) on the linkID website. It is sometimes just handier for a user to provide this information here than on the mobile.
Do so as follows
```java
authenticationContext.getSubjectAttributes().put( "custom.attribute", Collections.<Serializable>singletonList( "custom.value" ) );
```

If you want to create a linkID payment, you simply set the payment context to the authentication context in a similar way as follows
```java
authenticationContext.setPaymentContext( new PaymentContextDO( 200, Currency.EUR ) );
``` 
Read more about payments [here](https://github.com/link-nv/linkid-sdk/wiki/Payments)

If you want to use the callback feature, you set the callback configuration to the authentication context as follows
```java
authenticationContext.setCallback( new CallbackDO( "https://yourdomain.be/callback", null, true ) );
```

Read moe about callbacks [here](https://github.com/link-nv/linkid-sdk/wiki/Callback)