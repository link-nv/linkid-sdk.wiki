There are examples available showing the basics on how to setup your webapp to use linkID.
All these examples have been configured to work out of the box against the [linkID demo environment](https://demo.linkid.be)

Simply clone our repo, build those examples and drop em in tomcat and you should be good to go.
You'll just need to change the **example.host** maven properties in the examples.

These examples have all been tested in tomcat 6, you can find the source code [here](https://github.com/link-nv/linkid-sdk/tree/master/examples).

## SAML v2.0 POST binding

[This example](https://github.com/link-nv/linkid-sdk/tree/master/examples/example-mobile) shows how to integrate using this binding. 

It is preconfigured to work with the linkID demo environment via the **linkid.host** maven property.
You'll need to change the **example.host** maven properties to your local host.
Both maven properties can be changed [here](https://github.com/link-nv/linkid-sdk/blob/master/examples/example-mobile/pom.xml)

You can find they keystore used to sign the authentication request [here](https://github.com/link-nv/linkid-sdk/tree/master/examples/example-mobile/src/main/resources).

They keystore gets loaded by the **ExampleMobileKeyProviderService** class that is configured in the web.xml

## HAWS binding

[This example](https://github.com/link-nv/linkid-sdk/tree/master/examples/example-mobile-haws-username) shows how to integrate this binding using the WS-Security username token profile.

It is preconfigured to work with the linkID demo environment via the **linkid.host** maven property.
You'll need to change the **example.host** maven properties to your local host.
Both maven properties can be changed [here](https://github.com/link-nv/linkid-sdk/blob/master/examples/example-mobile-haws-username/pom.xml)


The username password is configured in the [web.xml](https://github.com/link-nv/linkid-sdk/blob/master/examples/example-mobile-haws-username/src/main/webapp/WEB-INF/web.xml)
