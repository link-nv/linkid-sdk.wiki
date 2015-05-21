When starting a linkID authentication / payment from a mobile browser on iOS, you cannot directly land back when the linkID app is finished on the tab that started the process. (This is not the case for Android)

For this, linkID can append [x-callback](http://x-callback-url.com/) parameters to the QR url to let the linkID app know where to land on when done.
For this to work if you are not using the HTTP Post binding, you will need to specify the user agent when you create the linkID authentication request. This way the linkID backend can know if it started on iOS Safari or iOS Chrome and change the callback parameters accordingly.

There are 3 landing pages that can be specified:
  * success
  * error
  * cancel

For which the defaults are respectively
  * service.linkid.be/linkid-mobile/#/cb-success
  * service.linkid.be/linkid-mobile/#/cb-error
  * service.linkid.be/linkid-mobile/#/cb-cancel

You can override these 3 landing pages in the LinkIDAuthenticationContext you pass along to the SDK.
  * [Java](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk/src/main/java/net/link/safeonline/sdk/configuration/LinkIDAuthenticationContext.java)
  * [PHP](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/LinkIDSaml2.php)
  * [.NET](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/api/LinkIDAuthenticationContext.cs)

The QR code URL will look something like this:
