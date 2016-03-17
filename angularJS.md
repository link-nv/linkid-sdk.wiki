# linkID AngularJS directive

## What it does: 
The directive handles the role of 'browser, app' in this sequence diagram.
![](https://github.com/link-nv/linkid-sdk/raw/master/images/linkid-sync.png)
more info about the diagram can be found here:
[linkID sdk / Authentication](https://github.com/link-nv/linkid-sdk/wiki/authentication)

## Example demo
An online demo can be found [here](https://demo.linkid.be/linkid-example-rest/).
In this example the client side is handled by this angularJS example, 
the back-end is a REST project in java. 
The project can be found on [this github page](https://github.com/link-nv/linkid-example-rest)

## Integration

### dependencies
This angularJS directive needs 4 dependencies to work
* First of all, angularJS (duh), the lowest version on which it is tested is v1.2.9, the highest 1.5.0.
* angular-resource
* The linkIDQR directive, which you can inject using this url: `<script src="//service.linkid.be/linkid-static/js/linkIDQR/angular-1.2.9/ng-linkid-qr-1.0.0.js"></script>`
* For the styling it requires this css file: `<link rel="stylesheet" href="//service.linkid.be/linkid-static/js/linkIDQR/angular-1.2.9/linkid-qr-1.0.0.css">`

### integration example

The name of the directive is linkidQr, so integration "goes a little something like this" (trademark runDMC):
`<whatever data-linkid-qr>` just like that (and that's the way it is).

### Arguments