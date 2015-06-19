There is a small client side part to integrate with linkID. You will need to include following javascript file where you will place the linkID login link.

 ```javascript
<script type="text/javascript" id="linkid-login-script" 
	src="https://demo.linkid.be/linkid-static/js/linkid.js"></script>
 ```

**NOTE** if you are going to production, don't forget to change **demo.linkid.be** to **service.linkid.be**

Add the following to your html for the linkID login link

```html
<div>
    <iframe id="linkid" style="display: none;"></iframe>
</div>
<div>
    <a id="linkid-login-link" class="linkid-login" 
        data-mobile-minimal="linkid" 
        data-login-href="./startlogin"
        data-completion-href="./authenticated">Login with linkID</a>
</div>
```

The iframe is where the QR code will be displayed. Note that the id of that iframe needs to match the value of the **data-mobile-minimal** attribute.

The **data-login-href** needs to match the servlet that will create and send the SAML v2.0 authentication request. Read more about that in the [Server side](https://github.com/link-nv/linkid-sdk/wiki/Server-side)

The **data-completion-href** points to the location the SDK will redirect to when it has handled the SAML v2.0 authentication response, i.e. the user has logged in.

Once the linkID javascript has found the linkID login link on your page and parsed the configuration, it will automatically add the **data-linkid-initialized=true** attribute to the link.

## More options

### data-mobile-force-reg

If the linkID mobile client scans a linkID QR code for the first time, it will always go into account registration mode. If the mobile client already was activated, it will go into authentication mode.
If you want to force the mobile client to go into account registration mode for some reason, add this attribute to the linkID login link. The value does not matter, the existence of it is enough.

### data-mobile-no-hide

The linkID login link will automatically get hidden once the authentication request is sent and handled, i.e. the iframe shows the linkID QR code. You can disable this by adding this attribute to the linkID login link. The value does not matter, the existence of it is enough.

### data-start-on-load

If you want to automatically start an authentication, i.e. show the linkID QR code when your page with the linkID login link loads, add this attribute to the linkID login link. The value does not matter, the existence of it is enough.

### data-protocol

There are 2 bindings you can use to integrate with linkID, the SAML v2.0 POST binding or the custom HAWS binding. If you do not specify the data-protocol attribute specifically, the POST binding will be used.
To use the HAWS binding add **data-protocol=HAWS** to the linkID login link. Use **SAML2** as value for the POST binding if you want to do so explicitly

### data-iframe-width, data-iframe-height

With these 2 optional options you can override the default width/height of the iframe. The default is 265.

## Layout Options

### login

To use the linkID image on your login button, all you need to do is add the 'linkid-btn' class
```html
<div>
    <iframe id="linkid" style="display: none;"></iframe>
</div>
<div>
    <a id="linkid-login-link" class="linkid-login linkid-btn" 
        data-mobile-minimal="linkid" 
        data-login-href="./startlogin"
        data-completion-href="./authenticated">Login with linkID</a>
</div>
```
this will add the following image to your linkID login:

![linkID logo](https://demo.linkid.be/linkid-static/img/linkid-logo-static.png)

the css of the linkID button is not added, so it will look ok on different design.
We prefer that the logo is on a button with a light background 

### linkID pay

If you are using linkID payment, you can add this image:

![linkID pay illustration](https://demo.linkid.be/linkid-static/img/linkid-pay-illustration.png)

By adding the class 'linkid-pay-example' next to the 'linkid-btn' class.
The height and width are the same as the qr-code that will be generated for the payment.
```html
<div>
    <iframe id="linkid" style="display: none;"></iframe>
</div>
<div>
    <a id="linkid-login-link" class="linkid-login linkid-btn linkid-pay-example" 
        data-mobile-minimal="linkid" 
        data-login-href="./startlogin"
        data-completion-href="./authenticated">Login with linkID</a>
</div>

``` 