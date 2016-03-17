## Info

Applications integrated with linkID can subscribe to following linkID topics:

* **urn:net:lin-k:linkid:topic:user:remove**
  * a user which has a subscription to your application was removed
* **urn:net:lin-k:linkid:topic:user:unsubscribe**
  * a user which has a subscription to your application removed his subscription 
* **urn:net:lin-k:linkid:topic:user:attribute:update**
  * a specific attribute you want to be notification about has been updated by a linkID user
* **urn:net:lin-k:linkid:topic:user:attribute:remove**
  * a specific attribute you want to be notification about has been removed by a linkID user
* **urn:net:lin-k:linkid:topic:user:identity:update**
  * an attribute in one of the identity profiles attached to your application has been modified or removed for a linkID user
* **urn:net:lin-k:linkid:topic:expired:authentication**
  * a linkID authentication session has expired
* **urn:net:lin-k:linkid:topic:expired:payment**
  * a linkID payment session has expired
* **urn:net:lin-k:linkid:topic:mandate:archived**
  * a linkID user's payment mandate has been archived
* **urn:net:lin-k:linkid:topic:ltqr:session:new**
  * a new client session was started for a LTQR of your application
* **urn:net:lin-k:linkid:topic:ltqr:session:cancel**
  * a client session for a LTQR of your application was canceled by a linkID user
* **urn:net:lin-k:linkid:topic:ltqr:session:update**
  * a client session for a LTQR of your application has finished for a linkID user
* **urn:net:lin-k:linkid:topic:config:update**
* **urn:net:lin-k:linkid:topic:payment:update**
* **urn:net:lin-k:linkid:topic:authentication:retrieved**
* **urn:net:lin-k:linkid:topic:authentication:success**
* **urn:net:lin-k:linkid:topic:authentication:payment:finished**
* **urn:net:lin-k:linkid:topic:authentication:canceled**
* **urn:net:lin-k:linkid:topic:authentication:failed**


* linkID user removed the connection with your application
* linkID user removed his/her account
* linkID user updated a linkID attribute
* linkID user removed a linkID attribute
* linkID user removed/update a linkID attribute for an attribute in your app's identity
* expired and unfinished authentication sessions
* expired and unfinished payment sessions
* archived payment mandates
* LTQR code was scanned
* LTQR code was finished
* linkID configuration was updated
* Payment order state update

If you wish to receive notifications for one of those events, contact a linkID administrator to enable this.
Note that off course you cannot receive notifications for other applications as the one you own or for attributes that are not enabled for your application

The notification will be a simple HTTP GET to a location you agree on with a linkID administrator and will look like this:

> https://{your-notification-location}?topic=urn%3Anet%3Alin-k%3Alinkid%3Atopic%3Auser%3Aattribute%3Aupdate&...

The query parameters depend on the type of topic.

The **topic** field will contain an URI with one of following values:
* urn:net:lin-k:linkid:topic:user:remove
* urn:net:lin-k:linkid:topic:user:unsubscribe
* urn:net:lin-k:linkid:topic:user:attribute:update
* urn:net:lin-k:linkid:topic:user:attribute:remove
* urn:net:lin-k:linkid:topic:user:identity:update
* urn:net:lin-k:linkid:topic:expired:authentication
* urn:net:lin-k:linkid:topic:expired:payment
* urn:net:lin-k:linkid:topic:mandate:archived
* urn:net:lin-k:linkid:topic:ltqr:session:new
* urn:net:lin-k:linkid:topic:ltqr:session:cancel
* urn:net:lin-k:linkid:topic:ltqr:session:update
* urn:net:lin-k:linkid:topic:config:update
* urn:net:lin-k:linkid:topic:payment:update
* urn:net:lin-k:linkid:topic:authentication:retrieved
* urn:net:lin-k:linkid:topic:authentication:success
* urn:net:lin-k:linkid:topic:authentication:payment:finished
* urn:net:lin-k:linkid:topic:authentication:canceled
* urn:net:lin-k:linkid:topic:authentication:failed

## Query parameters

The SDKs provide a util class for parsing the linkID notification message:
  * [Java](https://github.com/link-nv/linkid-sdk/blob/master/linkid-sdk/src/main/java/net/link/safeonline/sdk/util/LinkIDNotificationMessage.java)