<div align="center">
  <h2 align="right">Main Functions – roblox-js Wiki</h2>
</div>

[](#top)
- **Functions List**
  - [buy](#buy)
  - [demote](#demote)
  - [exile](#exile)
  - [forumPost](#forumpost)
  - [getForum](#getforum)
  - [getForumPost](#getforumpost)
  - [getMessages](#getmessages)
  - [getPlayers](#getplayers)
  - [getWall](#getwall)
  - [groupPayout](#grouppayout)
  - [handleJoinRequest](#handlejoinrequest)
  - [message](#message)
  - [post](#post)
  - [promote](#promote)
  - [setRank](#setrank)
  - [shout](#shout)
  - [upload](#upload)

***

### buy
##### asset/product[, price, jar]
Buys asset `asset` with `price` restrictions. This can be a single value or an object with `high` and `low` that sets the respective price limits (both inclusive). This allows you to buy assets with a minimum or maximum amount of robux that can be used or a single required value and therefore guarantees you can't be scammed by a sudden price change. If a price restriction is not set, the asset will be bought for however much it costs (works with free assets). You are able to use product instead of asset, the options in `product` are collected automatically if not provided.

**Arguments**
- _either_ asset (number)
- _or_ product (Object)
  - ProductId (number)
  - Creator (Object)
    - Id (number)
  - PriceInRobux (number)
  - _optional_ UserAssetId (number)
- _optional_ price (number/object)
  - high (number)
  - low (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- (Object)
  - productId (number)
  - price (number)

[Back to Top](#top)
***

### demote
##### group, target[, jar]
Alias of `changeRank(group, target, -1)`.

**Arguments**
- group (number)
- target (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- roles (Object)
  - newRole (Object)
    - Name (string)
    - Rank (number)
    - ID (number)
  - oldRole (Object)
    - Name (string)
    - Rank (number)
    - ID (number)

[Back to Top](#top)
***

### exile
##### group, target[, deleteAllPosts, senderRolesetId, jar]
Exiles user with userId `target` from `group` and using option `deleteAllPosts`. The `senderRolesetId` is retrieved automatically if it is not provided.

**Arguments**
- group (number)
- target (number)
- _optional_ deleteAllPosts
  - _default_ false
- _optional_ senderRolesetId
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### forumPost
##### forumId/postId, body[, subject, locked, jar]
Creates a new forum thread with `subject` and `body` in the subforum with `forumId`. Alternatively, reply to an existing post by providing `postId` instead. If `locked` is true, replies will be disabled (this technically works with both new threads and replies, but the latter obviously won't make a difference). Note that `subject` is required when making a new post but is optional when replying. To find `forumId` go to the subforum you want in a browser and check the end of the URL.

**Arguments**
- _either_ forumId (number)
- _or_ postId (number)
- body (string)
- _optional_ subject (string)
- _optional_ locked (boolean)
  - _default_ false
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- postId (number)

[Back to Top](#top)
***

### getForum
##### forumId[, jar]
Gets post information on the first page of the subforum with `forumId`.

Note that you must be logged in or supply a `jar` if you want up-to-date information and correct dates. This is because when you are not logged in the forum page will be cached by ROBLOX server-side and they will often return to you outdated information as well as dates which are not in your time zone.

**Arguments**
- forumId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- posts (Array)
  - post (Object)
    - id (number)
    - subject (string)
    - author (Object)
      - id (number)
      - name (string)
    - status (string)
      - _The name of the icon ROBLOX gives to the post, indicating whether it is a popular post, whether it has been read, whether it has been locked, etc._
    - replies (number)
    - views (number)
    - pinned (boolean)
      - _True if the post is pinned._
    - locked (boolean)
      - _True if the post is locked. However, if it is false it is not guaranteed that the post is unlocked._
    - lastPost (Object)
      - _Information about the most recent post made to the thread, including the thread itself._
      - author (string)
      - id (number)
      - date (Date)
    - totalPages (number)

[Back to Top](#top)
***

### getForumPost
##### postId[, page]
Gets replies to forum post with id `postId`. If `page` is specified it will only get posts from that specific page number or, if it is an array, all the posts from pages in the array, otherwise it will get all posts from all pages of the thread. If page is negative you can get the trailing pages of the forum post. For example, if a forum post has 10 pages total and you put -1 in page, only the posts from page 10 are returned. If you put -2, if would return page 9. You can put negative numbers in an array as well, sending [-1, -2] will return replies on both page 9 and page 10 (this is all to make it easier to read the latest replies on a post). Note that if there is an invalid page in an array of pages no error will occur but that page simply won't be collected.

If the post is actually a reply to a thread and not a thread itself, the function will automatically resolve the parent thread and then search for that specific post in the thread, returning only the reply. Using a page number when calling with a reply may result in unexpected behavior. Note that if the reply happens to be on the first page the function will not know the true total number of pages and replace it with -1.

The `getStatus` function is returned as a property of the promise and returns a very rough estimate of the percent completion.

An object is returned with the thread's posts in the `posts` array, they are in order from oldest to newest. For example, to get the latest post on a thread:
```javascript
rbx.getForumPost(201983178).then(function (thread) {
  console.log(thread.posts[thread.posts.length - 1]);
})
```

**Arguments**
- postId (number)
- _optional_ page (number/Array)

**Returns**

(Promise)
- thread (Object)
  - posts (Array)
    - reply (Object)
      - author (Object)
        - id (number)
        - name (string)
        - joinDate (Date)
        - postCount (number)
      - postId (number)
      - date (Date)
      - content (string)
      - parent (Object)
        _The id of the thread and well as the page the post was on (useful if the post itself was not a thread)_
        - id (number)
        - page (number)
  - totalPages (number)
  - subject (string)
  - resolved (number)
    - _NOTE: Will only be present if the post was a reply_

[Back to Top](#top)
***

### getMessages
##### [page, limit, tab, jar]
Gets messages in the inbox of player with `jar`. If `page` does not exist the entire inbox will be indexed, otherwise it will only do the specific page or a specific number of pages in an array. Similar to getForumPost, negative numbers can be used to get pages of the inbox starting from the end. Note that even though ROBLOX internally begins pages at 0, if you pass a page into this function it will automatically be adjusted. So the first page of the inbox is page 1 and not page 0.

If `limit` is defined that is the maximum number of messages that will be returned. Regardless of how many pages are specified, the function will automatically cut down request sizes to meet it. For example, if you do not specify a page number but enter in a limit of 30, the function will only get the first page and half of the second page (each page has 20 messages).

The `tab` option specifies which part of messages to index where `0` is the inbox, `1` is sent messages, and `3` is archived messages.

The `getStatus` function is returned as a property of the promise and returns a very rough estimate of the percent completion.

An object is returned with the thread's posts in the `posts` array, they are in order from newest to oldest. For example, to get your latest message:
```javascript
rbx.getMessages(1, 1).then(function (inbox) {
  console.log(inbox.messages[0]);
});
```

**Arguments**
- _optional_ page (number/Array)
- _optional_ limit (number)
- _optional_ tab (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- inbox (Object)
  - messages (Array)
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
  - totalPages (number)
  - total (number)

[Back to Top](#top)
***

### getPlayers
##### group[, rank/roleset/name, page]
Gets all players in `group` with `rank`, `roleset`, or `name`, which can be a single value or an array of values. If `rank` is not specified all players from all ranks of `group` are retrieved. If `page` (which can be a number or Array) is specified a specific page of that ranks players will be retrieved. Players are returned in the order they appear in the rank list, with higher ranks at the end. The field `rankIndex` specified the index of the rank the player is in on the list of ranks while `index` and `page` represents where the player is located in the list of players.

If a set of ranks was not specified and all players were retrieved, players will be returned in the order they appear on the site (same order in a rank) as well as the same order of ranks. In this case the owner of the group would always be the final player in the array. If a set of ranks is specified they are still kept in the same order per rank but the rank indexes and therefore the different groups of ranks will be parallel to the array.

The `getStatus` function is returned as a property of the promise and returns a very rough estimate of the percent completion.

**Arguments**
- group (number)
- _either_ rank (number)
- _or_ roleset (number)
- _or_ name (string)
- _optional_ page (number)

**Returns**

(Promise)
- group (Object)
  - players (Array)
    - player (Object)
      - id (number)
      - name (number)
      - online (boolean)
      - parent (Object)
        - role (Object)
          - Rank (number)
          - ID (number)
          - Name (string)
        - page (number)
        - rankIndex (number)
      - index (number)
  - total (number)
    - Total number of players in the rank(s). If none was specified this is the total number of players in the group from the member counter.

[Back to Top](#top)
***

### getWall
##### group[, page, jar]
Gets posts on the `group` wall. Parameter `page` may be a number or array where negative numbers indicate trailing pages, if it is not specified all pages of the wall will be retrieved.

The body of the post is in `content` and the `id` and `name` of the poster are stored in the `author` object. The `id` is the unique ID of the wall post that is internally used by ROBLOX. This serves no real use other than reporting it (although it can be used indirectly to track down specific posts).

The `getStatus` function is returned as a property of the promise and returns a very rough estimate of the percent completion.

**Arguments**
- group (number)
- _optional_ page (number/Array)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- wall (Object)
  - posts (Array)
    - post (Object)
      - content (string)
      - author (Object)
        - id (number)
        - name (string)
      - date (Date)
      - id (number)
    - totalPages (number)

[Back to Top](#top)
***

### groupPayout
##### group, member, amount[, recurring, usePercentage, jar]

Performs a payout in group with the groupId `group`. If `recurring` is true this will configure the recurring options for the group's payout _replacing all old values_, otherwise a one-time-payout is made. To clear the recurring payouts, pass in empty arrays to both member and amount. Argument `member` can either be a single userId or an array of userIds. If it is a single value `amount` must be as well, otherwise `amount` has to be a parallel array of equal length. If `usePercentage` is true `amount` percentage of the total group funds is paid to the members, otherwise it pays `amount` ROBUX. Note that recurring payouts are always percentages, and when `recurring` is true `usePercentage` is ignored.

**Arguments**
- group (number)
- members (number/Array)
  - _either_ `userId`
  - _or_ `[userId1, userId2]`
- amount (number/Array)
  - _either_ `amount`
  - _or_ `[amount1, amount2]`
- _optional_ recurring
  - _default_ false
- _optional_ usePercentage
  - _default_ false
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### handleJoinRequest
##### group, username, accept[, jar]
`Accept`s user with `username` into `group`. Note that `username` is case-sensitive.

**Arguments**
- group (number)
- username (string)
- accept (boolean)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### message
##### recipient, subject, message[, jar]
Sends a message with `body` and `subject` to the user with id `recipient`.

**Arguments**
- recipient (number)
- subject (string)
- body (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### post
##### group, message[, jar]
Posts message `message` on the group wall with groupId `group`.

**Arguments**
- group (number)
- message (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### promote
##### group, target[, jar]
Alias of `changeRank(group, target, 1)`.

**Arguments**
- group (number)
- target (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- roles (Object)
  - newRole (Object)
    - Name (string)
    - Rank (number)
    - ID (number)
  - oldRole (Object)
    - Name (string)
    - Rank (number)
    - ID (number)

[Back to Top](#top)
***

### setRank
##### group, target, rank/roleset/name[, jar]
Promotes player with userId `target` in group with groupId `group` to rank `rank`, roleset `roleset`, or name `name`. One is required but not all, use `roleset` to speed up requests and `name` if there are ambiguous ranks (same rank number). If a rank or name was passed the corresponding role will be returned.

**Arguments**
- group (number)
- target (number)
- _either_ rank (number)
- _or_ roleset (number)
- _or_ name (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- newRole (Object)
  - _NOTE: If the function was called directly with a roleset only `ID` is present_
  - Name (string)
  - Rank (number)
  - ID (number)

[Back to Top](#top)
***

### shout
##### group[, message, jar]
Shouts message `message` in the group with groupId `group`. Leaving `message` empty will clear the shout.

**Arguments**
- group (number)
- _optional_ message (string)
  - _default_ ""
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### upload
##### data[, itemOptions, asset, jar]
Uploads `data` to `asset` with `itemOptions`. If asset is empty a new asset will be created. Both the assetId as well as the assetVersionId are returned in a object. Note that `itemOptions` is _required when creating a new asset_. It is only optional when updating an old asset, which ignores `itemOptions` and only updates `data`.

If you want to upload a large file the best thing to do is pass in data as a stream:
```javascript
var fs = require('fs');
rbx.upload(fs.createReadStream('./model'), {name: 'Model'});
```

**Arguments**
- data (string/Stream)
- _optional_ itemOptions (Object)
  - name (string)
  - _optional_ description (string)
    - _default_ ""
  - copyLocked (boolean)
    - _default_ true
  - allowComments (boolean)
    - _default_ true
  - _optional_ groupId (number)
- asset (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- (Object)
  - AssetId (number)
  - AssetVersionId (number)

[Back to Top](#top)
***
