For .NET there are 2 projects, one containing the [.NET SDK](https://github.com/link-nv/linkid-sdk-dotnet/tree/master/linkid-sdk-dotnet) and one containing [examples on how to integrate](https://github.com/link-nv/linkid-sdk-dotnet/tree/master/linkid-example)

You can find the .NET releases [here](https://github.com/link-nv/linkid-sdk-dotnet/releases) together with the compiled .NET SDK.

## SAML v2.0 POST binding

[This example](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginMobile.aspx) shows how to integrate using this binding. 

Sending the SAML v2.0 authentication request and handling the incoming SAML v2.0 authentication response is all done in [LinkIDLogin.aspx](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LinkIDLogin.aspx.cs)

Change the **LOGINPAGE_LOCATION** variable to your local host and **KEY_DIR**, ... variables to where your keystore and certificates are stored. You can find the demo linkID application key and certificate [here](https://github.com/link-nv/linkid-sdk-dotnet/tree/master/linkid-example)

## HAWS binding

[This example](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LoginMobileHaws.aspx) shows how to integrate this binding using the WS-Security username token profile.

Sending the SAML v2.0 authentication request and handling the incoming SAML v2.0 authentication response is all done in [LinkIDLoginHaws.aspx](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/LinkIDLoginHaws.aspx.cs)

Change the **LOGINPAGE_LOCATION** variable to your local host.

**NOTE** to use this binding, WSE 3.0 needs to be installed. You can find the dll [here](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-example/linkid-example/Microsoft.Web.Services3.dll?raw=true) or you can install it using [this link](http://www.microsoft.com/en-us/download/details.aspx?id=14089)

## linkID user

Once the user has authenticated using either binding, all his attributes,... will be pushed in an [AuthenticationProtocolContext](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/auth/AuthenticationProtocolContext.cs) on the session specified by the **SESSION_AUTH_CONTEXT** variable in LinkIDLogin.aspx.cs and LinkIDLoginHaws.aspx.cs