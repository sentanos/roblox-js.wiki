<div align="center">
  <h2 align="right">Event Functions – roblox-js Wiki</h1>
</div>
[](#top)
- **Functions List**
  - [onForumPost](#onforumpost)
  - [onForumReply](#onforumreply)
  - [onFriendRequest](#onfriendrequest)
  - [onJoinRequestHandle](#onjoinrequesthandle)
  - [onMessage](#onmessage)
  - [onNotification](#onnotification)
  - [onShout](#onshout)
  - [onWallPost](#onwallpost)

***

### onForumPost
##### forumId[, includeReplies, jar]
This fires with new forum posts made in the subforum with the specified `forumId`. If `includeReplies` is enabled it will fire for replies to existing forum posts as well, otherwise it will only fire when a new thread is created. Note that when `includeReplies` is enabled and the post is a reply there will be limited information about the post and `isReply` will be true, although the parent thread information will be available in `parent`.

A user must be logged in in order to supply accurate information. This is because if the user is not logged in ROBLOX will cache forums server-side and return times that are not in the user's local time.

**Arguments**
- forumId (number)
- _optional_ includeReplies (boolean)
- _optional_ jar (CookieJar)

**Returns**

(EventEmitter)
- data
  _If the post is not a reply_
  - post (Object)
    - id (number)
    - subject (string)
    - author (Object)
      - id (number)
      - name (string)
    - status (string)
    - replies (number)
    - views (number)
    - pinned (boolean)
    - locked (boolean)
    - isReply
      - `false`
    - lastPost (Object)
      - author (string)
      - id (number)
      - date (Date)
  _If the post is a reply_
  - post (Object)
    - author (string)
    - id (number)
    - date (Date)
    - isReply
      - `true`
    - parent
      - id (number)
      - subject (string)
      - author (Object)
        - id (number)
        - name (string)
      - status (string)
      - replies (number)
      - views (number)
      - pinned (boolean)
      - locked (boolean)

[Back to Top](#top)
***

### onForumReply
##### postId
Fires when new posts are made onto the forum post with post ID `postId`.

**Arguments**
- postId (number)

**Returns**

(EventEmitter)
- data
  - reply (Object)
    - author (Object)
      - id (number)
      - name (string)
      - joinDate (Date)
      - online (boolean)
      - tag (string)
      - postCount (number)
    - postId (number)
    - date (Date)
    - content (string)
    - parent (Object)
      - id (number)
      - page (number)
      - subject (string)

[Back to Top](#top)
***

### onFriendRequest
##### [jar]
Fires when new friend requests are received.

**Arguments**
- _optional_ jar (CookieJar)

**Returns**

(EventEmitter)
- data
  - userId (number)

[Back to Top](#top)
***

### onJoinRequestHandle
##### group[, jar]
This function emits all join requests and waits until all of them have been resolved by firing the `handle` event with the request and either true or false. You can also pass a third argument `callback` to handle to execute once the join request has been handled. Once all requests on a page have been resolved, the next page is collected. Make sure that all join requests are handled in some way. Because this function has to wait for input, it does handle timeouts but does them within the function as opposed to within shortPoll.

To accept all new users that aren't on a blacklist and send them a message, for example:
```javascript
var blacklist = [1, 261]
var evt = rbx.onJoinRequestHandle(18)
evt.on('data', function (request) {
  rbx.getIdFromUsername(request.username).then(function (id) {
    for (var i = 0; i < blacklist.length; i++) {
      if (blacklist[i] === id) {
        evt.emit('handle', request, false);
        return;
      }
    }
    evt.emit('handle', request, true, function () {
      rbx.message(id, 'Welcome', 'Welcome to my group');
    });
  });
});
```

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Settings**
- event
  - onJoinRequestHandle (number)

**Returns**

(EventEmitter)
- data
  - request (Object)
    - name (string)
    - date (Date)
    - requestId (number)

[Back to Top](#top)
***

### onMessage
##### [jar]
Fires whenever a new message is received. Because it relies on `onNotification`, the logged in user's notification stream for messages must be enabled; however, it is one of the true events and does not rely on short polling.

**Arguments**
- _optional_ jar (CookieJar)

**Returns**

(EventEmitter)
- data
  - message (Object)
    - sender (Object)
      - userId (number)
      - name (string)
    - subject (string)
    - body (string)
    - created (Date)
    - updated (Date)
    - read (boolean)
    - parent (Object)
      - page (number)
    - id (number)

[Back to Top](#top)
***

### onNotification
##### [jar]
This is one of the only true streams, using web sockets to connect to ROBLOX's notification system. The logged in user must have relevant notifications enabled in their settings in order to receive notifications through this (of course). All notifications haven't been mapped out but what is known is that they all have a `name` and `message` (separate arguments to the `data` event), where `message` is an object that includes a field `type`.

For example, a new message notification would be detected as so:
```javascript
var notifications = rbx.onNotification();
notifications.on('data', function (name, message) {
  if (name === 'NotificationStream' && message.Type === 'NewNotification') {
    // A new message was received, retrieve the inbox to read it.
  }
});
```

**Arguments**
- _optional_ jar (CookieJar)

**Returns**

(EventEmitter)
- data
  - name (String)
  - message (Object)
    - type (String)

[Back to Top](#top)
***

### onShout
##### group[, jar]
Fires when there is a shout in the group with groupId `group`. If the shout was cleared a shout with a blank message and the current date will be fired.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

(EventEmitter)
- data
  - shout (Object)
    - message (string)
    - author (Object)
      - name (string)
      - userId (number)
    - date (Date)

[Back to Top](#top)
***

### onWallPost
##### group[, view, jar]
Fires when there is a new wall post in the group with groupId `group`. If `view` is enabled the wall posts viewstate will be returned in `view`, otherwise it will not be present.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

(EventEmitter)
- data
  - post (Object)
    - content (String)
    - author (Object)
      - id (number)
      - name (String)
    - date (Date)
    - id (number)
    - view (Object)
      - `__VIEWSTATE` (string)
      - `__VIEWSTATEGENERATOR` (string)
      - `__EVENTVALIDATION` (string)
      - `__RequestVerificationToken` (string)

[Back to Top](#top)
***
