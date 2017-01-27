<div align="center">
  <h2 align="right">Main Functions – roblox-js Wiki</h1>
</div>
[](#top)
- **Functions List**
  - [buy](#buy)
  - [exile](#exile)
  - [forumPost](#forumpost)
  - [getForumPost](#getforumpost)
  - [getPlayers](#getplayers)
  - [groupPayout](#grouppayout)
  - [handleJoinRequest](#handlejoinrequest)
  - [message](#message)
  - [post](#post)
  - [setRank](#setrank)
  - [shout](#shout)
  - [upload](#upload)

***

### buy
##### asset/product[, price, jar]
Buys asset `asset` with `price` restrictions. This can be a single value or an object with `high` and `low` that sets the respective price limits (both inclusive). This allows you to buy assets with a minimum or maximum amount of robux that can be used or a single required value and therefore guarantees you can't be scammed by a sudden price change. If a price restriction is not set, the asset will be bought for however much it costs (works with free assets). You are able to use product instead of asset, the options in `product` are collected automatically if not provided.

**Arguments**
- _either_ asset (number)
- _or_ product (object)
  - ProductId (number)
  - Creator (object)
    - Id (number)
  - PriceInRobux (number)
  - _optional_ UserAssetId (number)
- _optional_ price (number/object)
  - high (number)
  - low (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- (object)
  - productId (number)
  - price (number)

[Back to the Top](#top)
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

[Back to the Top](#top)
***

### forumPost
##### forumId/postId, body[, subject, locked, jar]
Creates a new forum thread with subject `subject` and body `body` in the subforum with ID `forumId`. Alternatively, reply to an existing post by providing `postId` instead. If `locked` is true, replies will be disabled (this technically works with both new threads and replies, but the latter obviously won't make a difference). Note that `subject` is required when making a new post but is optional when replying. To find `forumId` go to the subforum you want in a browser and check the end of the URL.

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

[Back to the Top](#top)
***

### getForumPost
##### postId[, page]
Gets replies to forum post with id `postId`. If `page` is specified it will get the specific page number or, if it is an array, all the pages in the array, otherwise it will get all pages of the forum post. If page is negative you can get the trailing pages of the forum post. For example, if a forum post has 10 pages total and you put -1 in page, only the posts from page 10 are returned. If you put -2, if would return page 9. You can put negative numbers in an array as well, sending [-1, -2] will return  (this is to make it easier to read the latest replies on a post).

Posts come with the information `author` with both the userId and name of the poster, `date` which is a javascript Date object of the post date (which _has_ been converted to UTC), `postId` with the id of the reply, and `content` with the actual body of the post.

If the post is actually a reply to a thread and not a thread itself, the function will automatically resolve the parent thread and then find that specific post in the thread. If this is the case only one item will be returned in "Page 1". Using a page number when calling with a reply may result in unexpected behavior. The parent postId as well as the parent page will be returned in `parent`. Note that if the reply happens to be on the first page the function will not know the true total number of pages and replace it with -1.

Pages are returned in an object, even if there is only one page. The key of the object will be its page number, so remember to iterate as an object. For example:
```javascript
rbx.getForumPost(201983178).then(function (forum) {
  var total = forum.totalPages;
  for (var page in forum.pages) {
    console.log('Page ' + page + ': ' + JSON.stringify(forum.pages[page], null, 2));
  }
  console.log('Total pages: ' + total);
});
```
The posts in each page, however, are in an array starting from 0 and ending at 24 (each forum page has 25 posts).

**Arguments**
- postId (number)
- _optional_ page (number/Array)

**Returns**

(Promise)
- thread (Object)
  - pages (Object)
    - page (number): replies (Array)
      - reply (Object)
        - author (Object)
          - userId (number)
          - name (string)
        - postId (number)
        - date (Date)
        - content (string)
  - totalPages (number)
  - parent (Object)
    - _NOTE: Will only be present if the post was a reply_
    - postId (number)
    - page (number)

[Back to the Top](#top)
***

### getPlayers
##### group[, rank, limit, online]
Gets all players to `limit` in `group` with `rank`. If `rank` is not specified or is set to `-1`, all players from `group` are retrieved.

`Limit` guarantees the outputted players are in the same order as they appear on the group page and that the number of these players is less than or equal to `limit`. A limit of `-1` is the same as no limit _but players will still be retrieved in order_, a limit of `-2` is the same as leaving limit empty. Note that because the pages have to be retrieved in order, adding a `limit` will make the function take considerably more time to complete.

If `online` is `true`, only players that are online at the time of the scraping will be outputted. Note that if `limit` is also set that the number of outputted players may not be equal to limit even if there are actually enough online players in the rank. This is because limit does not set the number of players to output, it only sets the number of pages (and players on those pages) to scan. You can find the number of pages that will be scanned with `ceil(limit / 12)` online players will be collected from this number of pages as long as the total is less than `limit`.

Ordering rules of the output is as follows:
- People in a single rank are _not_ guaranteed be in the same order as they show up on the actual group pages **except when limit is enabled**.
- Every page of players (12 players) _is_ guaranteed to be in the same order. It should be noted, though, that this doesn't mean every 12 players will be a single page. This is because the last page (which may not have 12 players) may not be added to the list last **except when limit is enabled** (in which case every 12 players is guaranteed to be one page).
- If rank was not specified and all players in the group are collected, every rank of players _is_ guaranteed to be in ascending order (lowest to highest rank). For example, the owner of the group is always the last player in the list (except when a bug has been used to add more players to the highest rank).

**Settings**
- interval (number)
  - _default_ 1000
  - This is how large a batch of requests is. To prevent the app from running out of memory, only a certain number of requests are made at once.
- delay (number)
  - _default_ 2000
  - This is the time (in milliseconds) that is waited after every batch of requests. This is mainly to stop ROBLOX from blocking you because of excessive scraping.

**Arguments**
- group (number)
- target (number)
- _optional_ online (boolean)
  - _default_ false
- _optional_ limit (number)
  - _default_ -2

**Returns**

(object)
- promise (Promise)
  - players (object)
    - name (string): userId (number)
- getStatus (function)
  - percent (number)
    - Current percentage of players indexed (out of the total number of members in the group)
      - This may be somewhat inaccurate due to ROBLOX's semi-broken member counter but it is guaranteed to be 100 when the function is complete.

[Back to the Top](#top)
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

[Back to the Top](#top)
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

[Back to the Top](#top)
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

[Back to the Top](#top)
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

[Back to the Top](#top)
***

### setRank
##### group, target, rank/roleset/name[, jar]
Promotes player with userId `target` in group with groupId `group` to rank `rank`, roleset `roleset`, or name `name`. One is required but not all, use `roleset` to speed up requests and `name` if there are ambiguous ranks (same rank number).

**Arguments**
- group (number)
- target (number)
- _either_ rank (number)
- _or_ roleset (number)
- _or_ name (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- newRoleSetId (number)

[Back to the Top](#top)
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

[Back to the Top](#top)
***

### upload
##### data[, itemOptions, asset, jar]
Uploads `data` to `asset` with `itemOptions`. If asset is empty a new asset will be created. Both the assetId as well as the assetVersionId are returned in a object. Note that `itemOptions` is _required when creating a new asset_. It is only optional when updating an old asset, which ignores `itemOptions` and only updates `data`.

**Arguments**
- data (String)
- _optional_ itemOptions (object)
  - name (String)
  - _optional_ description (String)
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
- (object)
  - AssetId (number)
  - AssetVersionId (number)

[Back to the Top](#top)
***
