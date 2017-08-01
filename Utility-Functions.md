<div align="center">
  <h2 align="right">Utility Functions – roblox-js Wiki</h1>
</div>
[](#top)
- **Functions List**
  - [acceptFriendRequest](#acceptfriendrequest)
  - [block](#block)
  - [changeRank](#changerank)
  - [clearSession](#clearsession)
  - [declineFriendRequest](#declinefriendrequest)
  - [follow](#follow)
  - [generalRequest](#generalrequest)
  - [getAction](#getaction)
  - [getBlurb](#getblurb)
  - [getCurrentUser](#getcurrentuser)
  - [getForumError](#getforumerror)
  - [getGeneralToken](#getgeneraltoken)
  - [getHash](#gethash)
  - [getIdFromUsername](#getidfromusername)
  - [getInputs](#getinputs)
  - [getJoinRequests](#getjoinrequests)
  - [getProductInfo](#getproductinfo)
  - [getRankInGroup](#getrankingroup)
  - [getRankNameInGroup](#getranknameingroup)
  - [getRole](#getrole)
  - [getRoles](#getroles)
  - [getRolesetInGroupWithJar](#getrolesetingroupwithjar)
  - [getSenderUserId](#getsenderuserid)
  - [getSession](#getsession)
  - [getShout](#getshout)
  - [getStatus](#getstatus)
  - [getUsernameFromId](#getusernamefromid)
  - [getVerification](#getverification)
  - [getVerificationInputs](#getverificationinputs)
  - [getWallPost](#getwallpost)
  - [handleJoinRequestId](#handlejoinrequestid)
  - [http](#http)
  - [jar](#jar)
  - [joinGroup](#joingroup)
  - [leaveGroup](#leavegroup)
  - [login](#login)
  - [removeFriend](#removefriend)
  - [sendFriendRequest](#sendfriendrequest)
  - [shortPoll](#shortpoll)
  - [unblock](#unblock)
  - [unfollow](#unfollow)

***

### acceptFriendRequest
##### userId[, jar]
Accepts friend requests from `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### block
##### userId[, jar]
Blocks the user with `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### changeRank
##### group, target, change[, jar]
Moves the user with userId `target` up or down the list of ranks in `group` by `change`. For example `changeRank(group, target, 1)` would promote the user 1 rank and `changeRank(group, target, -1)` would demote them down 1. Note that this simply follows the list, ignoring ambiguous ranks. The full `newRole` as well as the user's original `oldRole` is returned.

**Arguments**
- group (number)
- target (number)
- change (number)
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

### clearSession
##### jar
Removes the `.ROBLOSECURITY` cookie from `jar`. Note that this does not return a new jar, it simply changes the existing one.

**Arguments**
- jar (CookieJar)

**Returns**

(Promise)
- session (string)

[Back to Top](#top)
***

### declineFriendRequest
##### userId[, jar]
Declines friend requests from `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### follow
##### userId[, jar]
Follows the user with `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### generalRequest
##### url, events[, http, ignoreCache, getBody, jar]
Gets the verification inputs from `url` and sends a post request with data from `events`, returning the original body before the post request according to `getBody` and obeying the cache based on `ignoreCache`. Use `http` for custom request options for the post request; if url is contained, it will not replace the main url but the url used for getting verification tokens. This function is used for primitive site functions that involve ASP viewstates.

**Arguments**
- url (string)
- events (Object)
- _optional_ ignoreCache (boolean)
  - _default_ false
- _optional_ getBody (boolean)
  - _default_ false
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- (Object)
  - res (Object)
  - body (string)

[Back to Top](#top)
***

### getAction
##### row
Gets the action row for audit log text. Current supported types are: change rank, delete post, and change group status (shouts).

**Arguments**
- row (string)

**Returns**

- action (Object)
  - target (id)
  - params (Array)

[Back to Top](#top)
***

### getBlurb
##### userId
Gets the `blurb` of the user with the ID `userId`.

**Arguments**
- userId (number)

**Returns**

(Promise)
- blurb (string)

[Back to Top](#top)
***

### getCurrentUser
##### [option, jar]
Gets the current user logged into `jar` and returns an `option` if specified or all options if not.

**Arguments**
- _optional_ option (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- option (string) / options (Object)
  - `{"UserID":2470023,"UserName":"Froast","RobuxBalance":0,"TicketsBalance":0,"ThumbnailUrl":"http://t5.rbxcdn.com/60d4b74ae50199a7f887731cdf19d47a","IsAnyBuildersClubMember":false}`

[Back to Top](#top)
***

### getForumError
##### location[, append]
Processes some forum-related 302 error and returns a corresponding message. The argument `append` is optional and describes the calling function.

**Arguments**
- location (string)
- _optional_ append (string)

**Returns**

(Promise)
- (Error)

[Back to Top](#top)
***

### getGeneralToken
##### [jar]
Gets a general X-CSRF-TOKEN for APIs that don't return it after failure. This uses the https://api.roblox.com/sign-out/v1 API to get tokens.

**Arguments**
- url (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- x-csrf-token (string)

[Back to Top](#top)
***

### getHash
##### [jar]
Generates a unique hash for the given jar file `jar` or default if none is specified. Typically used to cache items that depend on session.

**Arguments**
- _optional_ jar (CookieJar)

**Returns**

- hash (string)

[Back to Top](#top)
***

### getIdFromUsername
##### username
Gets the `id` of user with `username` and caches according to settings.

**Arguments**
- username (string)

**Returns**

(Promise)
- id (number)

[Back to Top](#top)
***

### getInputs
##### html[, find]
Returns verification inputs on the page with the names in `find` - or all inputs if not provided. Typically used for ROBLOX requests working with ASP.NET.

**Arguments**
- html (string)
- _optional_ find (array)

**Returns**

- inputs (Object)
  - name (string): value (string)

[Back to Top](#top)
***

### getJoinRequests
##### group[, jar]
Gets the first page of join requests from `group`.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

- requests (Array)
  - request (Object)
    - username (string)
    - date (Date)
    - requestId (number)

[Back to Top](#top)
***

### getProductInfo
##### asset
Gets `info` of `asset` and caches according to settings.

**Arguments**
- asset (number)

**Returns**

(Promise)
- info (Object)
  - `{ "AssetId":123456789, "ProductId":24870409, "Name":"Hat", "Description":"", "AssetTypeId":8, "Creator":{"Id":1,"Name":"ROBLOX"}, "IconImageAssetId":0, "Created":"2015-06-25T20:07:49.147Z", "Updated":"2015-07-11T20:07:51.863Z", "PriceInRobux":350, "PriceInTickets":null, "Sales":0, "IsNew":true, "IsForSale":true, "IsPublicDomain":false, "IsLimited":false, "IsLimitedUnique":false, "Remaining":null, "MinimumMembershipLevel":0, "ContentRatingTypeId":0 }`

[Back to Top](#top)
***

### getRankInGroup
##### group, userId
Gets `rank` of user with `userId` in `group` and caches according to settings.

**Arguments**
- group (number)
- userId (number)

**Returns**

(Promise)
- rank (number)

[Back to Top](#top)
***

### getRankNameInGroup
##### group, userId
Gets the rank `name` of user with `userId` in `group` and caches according to settings.

**Arguments**
- group (number)
- userId (number)

**Returns**

(Promise)
- name (string)

[Back to Top](#top)
***

### getRole
##### group/roles, rank/name/id
Returns role information of rank `rank`, which can be a single rank or an array of ranks. The `roles` object can be passed in directly from the `getRoles` function or the `group` id can be given to retrieve it automatically. If an array of ranks is inputted a parallel array of roles is returned. Alternatively, the name `name` of the role can be searched for, this should be used if there are "ambiguous roles" that have the same rank. If ambiguous roles cannot be resolved an error will be thrown. The actual roleset `id` may be used as well.

**Arguments**
- roles (Object)
- _either_ rank (number/array)
- _or_ name (string/array)
- _or_ id (number/array)

**Returns**

(Promise)
- role (Object)
  - ID (number)
  - Name (string)
  - Rank (number)

[Back to Top](#top)
***

### getRoles
##### group
Returns role information of a group with groupId `group` in the form `[{"ID":number,"Name":"string","Rank":number},{"ID":number,"Name":"string","Rank":number}]`.

**Arguments**
- group (number)

**Returns**

(Promise)
- roles (Object)
  - ID (number)
  - Name (string)
  - Rank (number)

[Back to Top](#top)
***

### getRolesetInGroupWithJar
##### group[, jar]
Gets the `roleset` of the logged in user in `group`.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- rolesetId (number)

[Back to Top](#top)
***

### getSenderUserId
##### [jar]
Gets the user ID of the current logged in user and caches it permanently. This is needed for some functions.

**Arguments**
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- userId (number)

[Back to Top](#top)
***

### getSession
##### [jar]
Gets the `.ROBLOSECURITY` session cookie from `jar`, which is the default jar file if not specified.

**Arguments**
- _optional_ jar (CookieJar)

**Returns**
- session (string)

[Back to Top](#top)
***

### getShout
##### group[, jar]
Gets the current shout in `group`. If there is no shout the promise is fulfilled but nothing is returned.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- shout (Object)
  - message (string)
  - author (Object)
    - name (string)
    - id (number)
  - date (Date)

[Back to Top](#top)
***

### getStatus
##### userId
Gets the `status` message of the user with the ID `userId`.

**Arguments**
- userId (number)

**Returns**

(Promise)
- status (string)

[Back to Top](#top)
***

### getUsernameFromId
##### id
Gets `username` of user with `id` and caches according to settings.

**Arguments**
- id (number)

**Returns**

(Promise)
- username (string)

[Back to Top](#top)
***

### getVerification
##### url[, ignoreCache, getBody, jar]
Gets verification inputs off of `url` using `jar` and caches them. If `getBody` is true, the body and inputs will both be returned in an object. The `header` is the value of the `__RequestVerificationToken` cookie if it exists. If `ignoreCache` is enabled, the resulting tokens will not be cached.

**Arguments**
- url (string)
- _optional_ ignoreCache (boolean)
  - _default_ false
- _optional_ getBody (boolean)
  - _default_ false
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- response (Object)
  - _optional_ body: body (string)
  - inputs: name (string): value (string)
  - header (string)

[Back to Top](#top)
***

### getVerificationInputs
##### html/selector
Gets verification inputs from `html`. Short for `getInputs(html,['__VIEWSTATE','__VIEWSTATEGENERATOR','__EVENTVALIDATION, '__RequestVerificationToken']')`. Typically used for ROBLOX requests working with ASP.NET. If you have already loaded html with a parser you can pass the `selector` directly.

**Arguments**
- html (string)
- _or_ selector (function)

**Returns**

- inputs (Object)
  - name (string): value (string)

[Back to Top](#top)
***

### getWallPost
##### group, id[, page, view, jar]
Gets the post with `id`. If `view` is true `view` information will be returned, which can be used to do actions on the post. If `page` is known it can be given to speed up the request, otherwise it will be found automatically using a binary search.

**Arguments**
- group (number)
- _optional_ id (number)
- _optional_ page (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- post (Object)
  - content (string)
  - author (Object)
    - id (number)
    - name (string)
  - date (Date)
  - id (number)
  - parent (Object)
    - page (number)
    - index (number)
  - view (Object)
- totalPages (number)

[Back to Top](#top)
***

### handleJoinRequestId
##### group, requestId, accept[, jar]
Raw utility for handling join requests based on their unique `requestId`. If `accept` is true the user is accepted into `group`, otherwise they are denied.

**Arguments**
- group (number)
- requestId (number)
- accept (boolean)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### http
##### url[, options, ignoreLoginError]
Sends an http request to `url` with `options`. If `ignoreLoginError` is true the function will not error when the user is redirected to the ROBLOX login page, otherwise it will as detection for failed logins and preventing further errors. The custom option `verification` adds the token to the cookies as `__RequestVerificationToken`. _Note that if jar is a key in the options object but is still null, the default jar will be used_

**Arguments**
- url (string)
- _optional_ options (Object)
  - _optional_ verification (string)
- _optional_ ignoreLoginError (boolean)

**Returns**

(Promise)
- body (string)

[Back to Top](#top)
***

### jar
##### [sessionOnly]
Creates a jar file based on `sessionOnly`. Normally you will not need this argument as the function will use the default from settings.json. If for some other reason you need a jar file you can collect it this way, but without changing the settings it will not work.

**Arguments**
- sessionOnly (boolean)

**Returns**

- jar (CookieJar)

[Back to Top](#top)
***

### joinGroup
##### group[, useCache, jar]
Joins the group with id `group`. Unless `useCache` is enabled the function will not cache because errors will occur if joining or leaving the same group multiple times, you can enable it if you are only joining or leaving a group once or many differenct groups once.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### leaveGroup
##### group[, jar]
Leaves the group with id `group`. Unless `useCache` is enabled the function will not cache because errors will occur if joining or leaving the same group multiple times, you can enable it if you are only joining or leaving a group once or many differenct groups once.

**Arguments**
- group (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### login
##### username, password[, jar]
Logs into `username` with `password` and stores their cookie in `jar`.

**Arguments**
- username (string)
- password (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- userInfo (Object)
  - userId (number)

[Back to Top](#top)
***

### removeFriend
##### userId[, jar]
Removes friends with `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### sendFriendRequest
##### userId[, jar]
Sends a friend request to `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### shortPoll
##### getLatest, delay[, timeout]
This is the base for events that do not rely on true streams. The `getLatest` function receives some value that represents the latest version of something (eg. a date or unique ID) and determines if there is new information, every time it is fired it waits `delay` ms before being fired again. Every time it must return an object with the field `latest`, representing the latest value (which will not change if new information was not received), and an array `data` which has the new values (if there are multiple they each have their own index, if there is only one then it is by itself in the array). If `latest` is equal to -2, the returned data will be processed even if it is the initial run (which usually only establishes the latest value). If the return object has a true `repeat` value, the function latest will be run again immediately after. If `delay` is a string it will take the number from that string key in the `event` object of the settings.json file.

When the function is first called it will initialize `getLatest` with the value -1 and then emit the `connect` event. Whenever data is received, it will emit the `data` event for each value. If the `close` event is emitted the function will no longer run. If an error occurs the `error` event will be emitted, the function will log a retry and after the number of max retries as specified by settings, it will emit the `close` event.

The `getLatest` function will be marked as failed if it does not resolve within `timeout` ms (which can be disabled if timeout is negative). If getLatest fails for any reason (including timeout) it will be retried `maxRetries` times before stopping.

**Arguments**
- getLatest (function)
- delay (string/number)
- _optional_ timeout (number)
  - _Defaults to the timeout setting_

**Settings**
- event
  - maxRetries (number)
  - timeout (number)

**Returns**

(EventEmitter)

[Back to Top](#top)
***

### unblock
##### userId[, jar]
Unblocks the user with `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***

### unfollow
##### userId[, jar]
Unfollows the user with `userId`.

**Arguments**
- userId (number)
- _optional_ jar (CookieJar)

**Returns**

(Promise)

[Back to Top](#top)
***
