## Info

Data attributes are attributes which only an application can create, read, update and delete. To define such an attribute, you need to contact a linkID operator. You can also give other applications rights to use these attributes.

An example of this might be a membership type attribute you wish to push to linkID ( PREMIUM, ... ) which can be read by other applications.

## API

For this linkID provides an implementation of the [Liberty ID-WSF Data Services 2.1 specification](http://www.projectliberty.org/liberty/content/download/879/6213/file/liberty-idwsf-dst-v2.1.pdf)
Hence for this another webservice client has to be used.

* [Java](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk-api/src/main/java/net/link/safeonline/sdk/api/ws/data/client/LinkIDDataClient.java)
* [.NET](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/ws/data/DataClient.cs)
* [PHP](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/LinkIDDataClient.php)
