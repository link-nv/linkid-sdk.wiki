When the linkID mobile app is started from the mobile browser, the app will return to the following pages depending on the result:

  * https://service.linkid.be/linkid-mobile//#/cb-success
  * https://service.linkid.be/linkid-mobile//#/cb-error
  * https://service.linkid.be/linkid-mobile//#/cb-cancel

These are simple pages saying something along the lines, Success, close this tab to continue.

You can override these 3 pages by setting the 
 
  * mobileLandingSuccess
  * mobileLandingError
  * mobileLandingCancel

properties in the LinkIDAuthenticationContext.


