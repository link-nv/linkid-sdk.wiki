Applications integrated with linkID can subscribe to certain linkID events such as:
* linkID user removed the connection with your application
* linkID user removed his/her account
* linkID user updated a linkID attribute
* linkID user removed a linkID attribute
* linkID user removed/update a linkID attribute for an attribute in your app's identity
* expired and unfinished authentication sessions
* expired and unfinished payment sessions
* archived payment mandates

If you wish to receive notifications for one of those events, contact a linkID administrator to enable this.
Note that off course you cannot receive notifications for other applications as the one you own or for attributes that are not enabled for your application

The notification will be a simple HTTP GET to a location you agree on with a linkID administrator and will look like this:

> https://{your-notification-location}?topic=urn%3Anet%3Alin-k%3Alinkid%3Atopic%3Auser%3Aattribute%3Aupdate&userId=9fbb928d-e030-4eaf-b995-edd32f8315aa&filter=profile.familyName&info=2362a0d5-49a3-42da-bd88-1eddf9bb8704

The **topic** field will contain an URI with one of following values:
* urn:net:lin-k:linkid:topic:user:remove
* urn:net:lin-k:linkid:topic:user:unsubscribe
* urn:net:lin-k:linkid:topic:user:attribute:update
* urn:net:lin-k:linkid:topic:user:attribute:remove
* urn:net:lin-k:linkid:topic:user:identity:update
* urn:net:lin-k:linkid:topic:expired:authentication
* urn:net:lin-k:linkid:topic:expired:payment
* urn:net:lin-k:linkid:topic:mandate:archived


The **userId** field is the linkID user ID.

The **filter** field is an optional field depending on the event and will contain for example the attribute name

The **info** field is an optional field depending on the event and will contain for example the attribute id

If you receive a notification concerning an attribute of a user, you can fetch the updated attribute value using the linkID attribute web service. The clients for this web service can be found below:
* [Java WS Client](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk-saml2/src/main/java/net/link/safeonline/sdk/ws/attrib/AttributeClientImpl.java)
* [.NET WS Client](https://github.com/link-nv/linkid-sdk-dotnet/blob/master/linkid-sdk-dotnet/linkid-sdk-dotnet/src/main/cs/ws/attrib/AttributeClientImpl.cs)
* [PHP WS Client](https://github.com/link-nv/linkid-sdk-php/blob/master/linkid-sdk-php/LinkIDAttributeClient.php)