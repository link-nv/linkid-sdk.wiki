To get payment reports or parking session reports from linkID, there are 2 ways:

### Reporting Web Service

linkID provides a reporting WS where you can fetch:
##### Payment transactions filtered on
* time interval
* list of order references
* list of mandata references

##### Parking sessions filtered on
* time interval (optional filtered by list of parkings)
* list of bar codes
* list of ticket numbers
* list of dta keys
* list of parkings

The WS clients can be found here:
* [Java WS Client](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk-saml2/src/main/java/net/link/safeonline/sdk/ws/reporting/ReportingServiceClientImpl.java)
* [.NET WS Client](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/ws/reporting/ReportingClientImpl.cs)
* PHP WS Client: *coming soon*

### linkid-owner site

linkID provides a [linkID owner website](http://service.linkid.be/linkid-owner/#/dashboard) where you can view all the linkID applications you own.
From there you can download payment and parking reports in CSV format.
The reports are generated on a monthly basis and you will be notified by e-mail once a new report is available. You can also get the current month's generated immediately from the site.
To become a linkID owner you will need to talk to someone at linkID for setting this up.
