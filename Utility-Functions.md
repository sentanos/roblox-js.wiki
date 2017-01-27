<div align="center">
  <h2 align="right">Utility Functions – roblox-js Wiki</h1>
</div>
[](#top)
- **Functions List**
  - [clearSession](#clearsession)
  - [generalRequest](#generalrequest)
  - [getBlurb](#getblurb)
  - [getCurrentUser](#getcurrentuser)
  - [getForumError](#getforumerror)
  - [getGeneralToken](#getgeneraltoken)
  - [getHash](#gethash)
  - [getIdFromUsername](#getidfromusername)
  - [getInputs](#getinputs)
  - [getProductInfo](#getproductinfo)
  - [getRankInGroup](#getrankingroup)
  - [getRole](#getrole)
  - [getRoles](#getroles)
  - [getRolesetInGroupWithJar](#getrolesetingroupwithjar)
  - [getSession](#getsession)
  - [getUsernameFromId](#getusernamefromid)
  - [getVerification](#getverification)
  - [getVerificationInputs](#getverificationinputs)
  - [http](#http)
  - [jar](#jar-3)
  - [login](#login)

***

### clearSession
##### jar
Removes the `.ROBLOSECURITY` cookie from `jar`. Note that this does not return a new jar, it simply changes the existing one.

**Arguments**
- jar (CookieJar)

**Returns**
- session (String)

[Back to the Top](#top)
***

### generalRequest
##### url, events[, http, ignoreCache, getBody, jar]
Gets the verification inputs from `url` and sends a post request with data from `events`, returning the original body before the post request according to `getBody` and obeying the cache based on `ignoreCache`. Use `http` for custom request options; if url is contained, it will not replace the main url but the url used for getting verification tokens. This function is used for primitive site functions that involve ASP viewstates.

**Arguments**
- url (String)
- events (object)
- _optional_ ignoreCache (boolean)
  - _default_ false
- _optional_ getBody (boolean)
  - _default_ false
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- (object)
  - res (object)
  - body (String)

[Back to the Top](#top)
***

### getBlurb
##### userId
Gets the `blurb` of the user with the ID `userId`.

**Arguments**
- userId (number)

**Returns**

(Promise)
- blurb (string)

[Back to the Top](#top)
***

### getCurrentUser
##### [option, jar]
Gets the current user logged into `jar` and returns an `option` if specified or all options if not.

**Arguments**
- _optional_ option (string)
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- option (string) / options (object)
  - `{"UserID":2470023,"UserName":"Froast","RobuxBalance":0,"TicketsBalance":0,"ThumbnailUrl":"http://t5.rbxcdn.com/60d4b74ae50199a7f887731cdf19d47a","IsAnyBuildersClubMember":false}`

[Back to the Top](#top)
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

[Back to the Top](#top)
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

[Back to the Top](#top)
***

### getHash
##### [jar]
Generates a unique hash for the given jar file `jar` or default if none is specified. Typically used to cache items that depend on session.

**Arguments**
- _optional_ jar (CookieJar)

**Returns**

- hash (string)

[Back to the Top](#top)
***

### getIdFromUsername
##### username
Gets the `id` of user with `username` and caches according to settings.

**Arguments**
- username (string)

**Returns**

(Promise)
- id (number)

[Back to the Top](#top)
***

### getInputs
##### html[, find]
Returns verification inputs on the page with the names in `find` - or all inputs if not provided. Typically used for ROBLOX requests working with ASP.NET.

**Arguments**
- html (string)
- _optional_ find (array)

**Returns**

- inputs (object)
  - name (string): value (string)

[Back to the Top](#top)
***

### getProductInfo
##### asset
Gets `info` of `asset` and caches according to settings.

**Arguments**
- asset (number)

**Returns**

(Promise)
- info (object)
  - `{ "AssetId":123456789, "ProductId":24870409, "Name":"Hat", "Description":"", "AssetTypeId":8, "Creator":{"Id":1,"Name":"ROBLOX"}, "IconImageAssetId":0, "Created":"2015-06-25T20:07:49.147Z", "Updated":"2015-07-11T20:07:51.863Z", "PriceInRobux":350, "PriceInTickets":null, "Sales":0, "IsNew":true, "IsForSale":true, "IsPublicDomain":false, "IsLimited":false, "IsLimitedUnique":false, "Remaining":null, "MinimumMembershipLevel":0, "ContentRatingTypeId":0 }`

[Back to the Top](#top)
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

[Back to the Top](#top)
***

### getRole
##### roles, rank/name
Returns role information of rank `rank`, which can be a single rank or an array of ranks, from a `roles` group role object (that can be retrieved from getRoles). If an array of ranks is inputted a parallel array of roles is returned. Alternatively, the name `name` of the role can be searched for, this should be used if there are "ambiguous roles" that have the same rank. If ambiguous roles cannot be resolved an error will be thrown.

**Arguments**
- roles (object)
- _either_ rank (number/array)
- _or_ name (string/array)


**Returns**

- role (object)
  - ID (number)
  - Name (string)
  - Rank (number)

[Back to the Top](#top)
***

### getRoles
##### group
Returns role information of a group with groupId `group` in the form `[{"ID":number,"Name":"string","Rank":number},{"ID":number,"Name":"string","Rank":number}]`.

**Arguments**
- group (number)

**Returns**

(Promise)
- roles (object)
  - ID (number)
  - Name (string)
  - Rank (number)

[Back to the Top](#top)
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

[Back to the Top](#top)
***

### getSession
##### jar
Gets the `.ROBLOSECURITY` session cookie from `jar`.

**Arguments**
- jar (CookieJar)

**Returns**
- session (String)

[Back to the Top](#top)
***

### getUsernameFromId
##### id
Gets `username` of user with `id` and caches according to settings.

**Arguments**
- id (number)

**Returns**

(Promise)
- username (string)

[Back to the Top](#top)
***

### getVerification
##### url[, ignoreCache, getBody, jar]
Gets verification inputs off of `url` using `jar` and caches them. If `getBody` is true, the body and inputs will both be returned in an object. If `ignoreCache` is enabled, the resulting tokens will not be cached.

**Arguments**
- url (string)
- _optional_ ignoreCache (boolean)
  - _default_ false
- _optional_ getBody (boolean)
  - _default_ false
- _optional_ jar (CookieJar)

**Returns**

(Promise)
- response (object)
  - body: body (string)
  - inputs: name (string): value (string)

[Back to the Top](#top)
***

### getVerificationInputs
##### html
Gets verification inputs from `html`. Short for `getInputs(html,['__VIEWSTATE','__VIEWSTATEGENERATOR','__EVENTVALIDATION, '__RequestVerificationToken']')`. Typically used for ROBLOX requests working with ASP.NET.

**Arguments**
- html (string)

**Returns**

- inputs (object)
  - name (string): value (string)

[Back to the Top](#top)
***

### http
##### url[, options]
Sends an http request to `url` with `options`. _Note that if jar is a key in the options object but is still null, the default jar will be used_

**Arguments**
- url (string)
- _optional_ options (object)

**Returns**

(Promise)
- body (string)

[Back to the Top](#top)
***

### jar
##### [sessionOnly]
Creates a jar file based on `sessionOnly`. Normally you will not need this argument as the function will use the default from settings.json. If for some other reason you need a jar file you can collect it this way, but without changing the settings it will not work.

**Arguments**
- sessionOnly (boolean)

**Returns**

- jar (CookieJar)

[Back to the Top](#top)
***

### login
##### username, password[, jar]
Logs into `username` with `password` and stores their cookie in `jar`.

*Arguments*
- username (string)
- password (string)
- _optional_ jar (CookieJar)

*Returns*

(Promise)
- userInfo (object)
  - userId (number)

[Back to the Top](#top)
***
