The PHP examples can be found [here](https://github.com/link-nv/linkid-sdk-php/tree/master/linkid-sdk-php/examples)

You can find the PHP releases [here](https://github.com/link-nv/linkid-sdk-php/releases).

[This example](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LoginMobile.php) shows how to integrate linkID.
It also shows how to add attribute suggestions and a payment context by default. Outcomment em if they do not apply.

Creating and sending the authentication request and handling the authentication response is all done in [LinkIDLogin.php](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/LinkIDLogin.php)

Change the **$loginPage** to match your environment.
All the configuration for the example ( as well as for the web service client examples ) is done in [ExampleConfig.php](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/examples/ExampleConfig.php)

## linkID user

Once the user has authenticated, all his attributes,... will be pushed in an [LinkIDAuthnContext](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/LinkIDAuthnContext.php) on the session specified by the **$authnContextParam** variable in the ExampleConfig.php