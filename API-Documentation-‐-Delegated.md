# Delegated / General Use APIs

Usually accessible by `authorization_code` grant. Users typically have permissions to access all these APIs at the time of account creation. All API calls are made on behalf of the user associated with the token.

<details>
<summary>
<h2>Create User</h2>
<br/>
Creates a user.
</summary>

### Authentication

No Authentication

### Scope

NA

### Special Instructions

After account creation, a code is sent to the user's email which should be exchanged again in POST /user/verify-email to activate the account. APIs are accessible only after account activation. If `user.account-creation.require-email-verification` is false, accounts are automatically marked as email verified while being created.

### URL

<b>POST /user/create</b>

### Request Body

| Parameter        | Type   | Description                                                                 | Required / Optional |
| ---------------- | ------ | --------------------------------------------------------------------------- | ------------------- |
| username         | string | Username for the user. Contains text, numbers and \_ and at least 8 letters | Required            |
| firstName        | string | First name of the user.                                                     | Required            |
| lastName         | string | Last name of the user.                                                      | Required            |
| email            | string | Email address of the user.                                                  | Required            |
| password         | string | Password for the user.                                                      | Required            |
| phoneCountryCode | string | Valid country code.                                                         | Optional            |
| phone            | string | Phone number of the user.                                                   | Optional            |

### Request Sample (JSON)

```json
{
  "username": "john_doe",
  "firstName": "John",
  "lastName": "Doe",
  "phoneCountryCode": "+00",
  "phone": "0000000000",
  "email": "user@example.com",
  "password": "$uper&ecurePassw0rd"
}
```

### Response Parameters

| Parameter | Type    | Description |
| --------- | ------- | ----------- |
| ok        | integer | 0 or 1      |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Verify Email</h2>
<br/>
Marks the user's account associated with the auto generated code as a verified.
</summary>

### Authentication

No Authentication

### Scope

NA

### URL

<b>POST /user/verify-email</b>

### Request Body

| Parameter | Type   | Description            | Required / Optional |
| --------- | ------ | ---------------------- | ------------------- |
| code      | string | Code received in email | Required            |

### Request Sample (JSON)

```json
[
  {
    "code": "xxx-yyy-zzz-111-222-333"
  }
]
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Login</h2>
<br/>
Creates a cookie session and returns user details. To be called before calling /oauth/token.
</summary>

### Authentication

No Authentication

### Scope

NA

### URL

<b>POST /user/login</b>

### Request Body

| Parameter | Type   | Description                                                                 | Required / Optional |
| --------- | ------ | --------------------------------------------------------------------------- | ------------------- |
| username  | string | Username for the user. Contains text, numbers and \_ and at least 8 letters | Required            |
| email     | string | Email address of the user.                                                  | Required            |
| password  | string | Password for the user.                                                      | Required            |
| userAgent | string | User Agent of the browser.                                                  | Required            |

### Request Sample (JSON)

```json
{
  "username": "john_doe",
  "email": "user@example.com",
  "password": "$uper&ecurePassw0rd",
  "userAgent": "Mozilla/5.0 (iPhone; CPU iPhone OS 17_1_1 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.1 Mobile/15E148 Safari/604.1"
}
```

### Response Data Parameters

| Parameter   | Type   | Description                                     |
| ----------- | ------ | ----------------------------------------------- |
| userInfo    | object | The user details                                |
| 2faEnabled  | object | Specifies if 2FA is enabled for the user        |
| sessionHash | object | Unqiue ID for the session to be sent in /do-2fa |

### Response Sample - Without 2FA

```json
{
  "ok": 1,
  "data": {
    "2faEnabled": false,
    "user": {
      "_id": "507f1f77bcf86cd799439011",
      "firstName": "John",
      "middleName": null,
      "lastName": "Doe",
      "gender": "male",
      "username": "john_doe",
      "role": "user",
      "bio": "Grab a straw, because you suck.",
      "designation": "Software Engineer",
      "profilePictureUrl": "https://profile.picture/url",
      "pronouns": "he/him",
      "verified": true,
      "varifiedDate": "2023-09-12T15:50:58.690Z",
      "customLink": "https://custom.link",
      "followingCount": 0,
      "followerCount": 0,
      "isPrivate": true,
      "isSubscribed": true,
      "subscriptionTier": "string",
      "subscriptionExpiry": "2023-09-12T15:50:58.691Z",
      "isBanned": true,
      "isRestricted": true,
      "email": "john_doe@example.com",
      "phone": "string",
      "customData": {}
    }
  }
}
```

### Response Sample - With 2FA

```json
{
  "ok": 1,
  "data": {
    "2faEnabled": true,
    "sessionHash": "0f4e1ea6-9f2f-4239-96ec-64cbfc7e4815",
    "user": {
      "_id": "507f1f77bcf86cd799439011",
      "username": "john_doe",
      "email": "john_doe@example.com"
    }
  }
}
```

</details>

<details>
<summary>
<h2>Do 2FA</h2>
<br/>
Complete Two-Factor authentication for a user after `/login`.
</summary>

### Authentication

No Authentication

### URL

<b>POST /user/do-2fa</b>

### Request Body

| Parameter   | Type   | Description                                      | Required / Optional |
| ----------- | ------ | ------------------------------------------------ | ------------------- |
| target      | string | ID of the user for whom 2FA has to be completed. | Required            |
| code        | string | 2FA code.                                        | Required            |
| sessionHash | string | Unique code for the login from /login API.       | Required            |

### Request Sample (JSON)

```json
[
  {
    "target": "507f1f77bcf86cd799439011",
    "code": 22625
  }
]
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "user": {
      "_id": "507f1f77bcf86cd799439011",
      "firstName": "John",
      "middleName": null,
      "lastName": "Doe",
      "gender": "male",
      "username": "john_doe",
      "role": "user",
      "bio": "Grab a straw, because you suck.",
      "designation": "Software Engineer",
      "profilePictureUrl": "https://profile.picture/url",
      "pronouns": "he/him",
      "verified": true,
      "varifiedDate": "2023-09-12T15:50:58.690Z",
      "customLink": "https://custom.link",
      "followingCount": 0,
      "followerCount": 0,
      "isPrivate": true,
      "isSubscribed": true,
      "subscriptionTier": "string",
      "subscriptionExpiry": "2023-09-12T15:50:58.691Z",
      "isBanned": true,
      "isRestricted": true,
      "email": "john_doe@example.com",
      "phone": "string",
      "customData": {}
    }
  }
}
```

</details>

<details>
<summary>
<h2>Enable 2FA</h2>
<br/>
Enable Two-Factor authentication for the user.
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:profile:2fa:write`

### URL

<b>POST /user/2fa</b>

### Request Body

| Parameter | Type    | Description | Required / Optional |
| --------- | ------- | ----------- | ------------------- |
| state     | boolean | 2FA status. | Required            |

### Request Sample (JSON)

```json
[
  {
    "state": true
  }
]
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Logout</h2>
<br/>
Logs out the current user.
</summary>

### Authentication

Requires a delegated authentication

### Scope

NA

### URL

<b>GET /user/logout</b>

### Response Parameters

| Parameter | Type    | Description |
| --------- | ------- | ----------- |
| ok        | integer | 0 or 1      |

### Response Sample

```json
{
  "ok": 1
}
```

</details>
<details>
<summary>
<h2>Logout All</h2>
<br/>
Logs out all sessions and invalidates all access and refresh tokens of the current user.
</summary>

### Authentication

Requires a delegated authentication

### Scope

NA

### URL

<b>GET /user/logout-all</b>

### Response Parameters

| Parameter | Type    | Description |
| --------- | ------- | ----------- |
| ok        | integer | 0 or 1      |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Generate Password Reset Code</h2>
<br/>
Generate code to initiate a password reset.
</summary>

### Authentication

No Authentication

### Scope

NA

### Special Instructions

A code is sent to the email sent in the request which should be exchanged to reset password.

### URL

<b>GET /user/code</b>

### Query Parameters

| Parameter | Type   | Description       | Required / Optional |
| --------- | ------ | ----------------- | ------------------- |
| email     | string | Email of the user | Required            |

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Reset Password</h2>
<br/>
Change the password of the user who initiated password reset in GET /user/code.
</summary>

### Authentication

Requires code from email

### Scope

NA

### URL

<b>POST /user/reset-password</b>

### Request Body

| Parameter | Type   | Description            | Required / Optional |
| --------- | ------ | ---------------------- | ------------------- |
| code      | string | Code received in email | Required            |
| password  | string | New password           | Required            |

### Request Sample (JSON)

```json
[
  {
    "code": "xxx-yyy-zzz-111-222-333",
    "password": "new_Passw0rd"
  }
]
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Switch to Private Account</h2>
<br/>
Mark a user's account as private or public.
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:profile:write`

### URL

<b>POST /user/private</b>

### Request Body

| Parameter | Type    | Description     | Required / Optional |
| --------- | ------- | --------------- | ------------------- |
| state     | boolean | Private status. | Required            |

### Request Sample (JSON)

```json
[
  {
    "state": true
  }
]
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Get Current User Details</h2>
<br/>
Get information about the current user.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:profile:read`

### URL

<b>GET /user/me</b>

### Response Data Parameters

| Parameter | Type   | Description              |
| --------- | ------ | ------------------------ |
| user      | object | User information object. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "user": [
      {
        "_id": "507f1f77bcf86cd799439011",
        "firstName": "John",
        "middleName": null,
        "lastName": "Doe",
        "gender": "male",
        "username": "john_doe",
        "role": "user",
        "bio": "Grab a straw, because you suck.",
        "designation": "Software Engineer",
        "profilePictureUrl": "https://image.com/url",
        "pronouns": "he/him",
        "verified": true,
        "verifiedDate": "2023-09-09T13:45:52.505Z",
        "customLink": "https://custom.link",
        "followingCount": 250,
        "followerCount": 1058,
        "isPrivate": true,
        "isSubscribed": true,
        "subscriptionTier": "basic",
        "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
        "isBanned": false,
        "isRestricted": false,
        "email": "john.doe@example.com",
        "phone": "0000000000",
        "customData": {}
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Update User Info</h2>
<br/>
Updates the user's profile details.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:write`

### Before You Start

Adjust the editable fields for the system using option `user.profile.editable-fields`.

### URL

<b>PATCH /user/me</b>

### Request Body

| Parameter        | Type   | Description                                                                 | Required / Optional |
| ---------------- | ------ | --------------------------------------------------------------------------- | ------------------- |
| target           | string | `_id` of the user.                                                          | Optional            |
| username         | string | Username for the user. Contains text, numbers and \_ and at least 8 letters | Optional            |
| firstName        | string | First name of the user.                                                     | Optional            |
| lastName         | string | Last name of the user.                                                      | Optional            |
| email            | string | Email address of the user.                                                  | Optional            |
| password         | string | Password for the user.                                                      | Optional            |
| role             | string | Role of the user.                                                           | Optional            |
| phoneCountryCode | string | Valid country code.                                                         | Optional            |
| phone            | string | Phone number of the user.                                                   | Optional            |

### Request Sample (JSON)

```json
{
  "username": "john_doe",
  "firstName": "John",
  "lastName": "Doe",
  "role": "user",
  "phoneCountryCode": "+00",
  "phone": "0000000000",
  "email": "user@example.com",
  "password": "$uper&ecurePassw0rd"
}
```

### Response Parameters

| Parameter | Type    | Description |
| --------- | ------- | ----------- |
| ok        | integer | 0 or 1      |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Get User Details by ID</h2>
<br/>
Get information about a user.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:profile:read`

### URL

<b>GET /user/:userId</b>

### Response Data Parameters

| Parameter | Type   | Description              |
| --------- | ------ | ------------------------ |
| user      | object | User information object. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "user": [
      {
        "_id": "507f1f77bcf86cd799439011",
        "firstName": "John",
        "middleName": null,
        "lastName": "Doe",
        "gender": "male",
        "username": "john_doe",
        "role": "user",
        "bio": "Grab a straw, because you suck.",
        "designation": "Software Engineer",
        "profilePictureUrl": "https://image.com/url",
        "pronouns": "he/him",
        "verified": true,
        "verifiedDate": "2023-09-09T13:45:52.505Z",
        "customLink": "https://custom.link",
        "followingCount": 250,
        "followerCount": 1058,
        "isPrivate": true,
        "isSubscribed": true,
        "subscriptionTier": "basic",
        "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
        "isBanned": false,
        "isRestricted": false,
        "email": "john.doe@example.com",
        "phone": "0000000000",
        "customData": {}
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Get Invite Codes</h2>
<br/>
Retrieves invite codes for a user.
</summary>

### Authentication

Requires a delegated authentication

### Scope

`delegated:social:invite-code:read`

### URL

<b>GET /user/invite-codes</b>

### Before You Start

Read more about the Invite-Only system [here](https://github.com/shrihari-prakash/liquid/wiki/Features#invite-only-mode).

### Response Data Parameters

| Parameter   | Type  | Description                                                                                          |
| ----------- | ----- | ---------------------------------------------------------------------------------------------------- |
| inviteCodes | array | Array of invite codes. Absence of `targetId` parameter in objects means the invite code is not used. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "inviteCodes": [
      {
        "code": "GU-2526-1687389089010",
        "createdAt": "2023-06-21T16:31:29.012Z",
        "updatedAt": "2023-09-06T15:07:42.794Z",
        "targetId": "64f895bec011931326757de6"
      },
      {
        "code": "IE-2949-1687895089010",
        "createdAt": "2023-06-21T16:31:29.012Z",
        "updatedAt": "2023-06-21T16:31:29.012Z"
      },
      {
        "code": "RN-9486-1687365089009",
        "createdAt": "2023-06-21T16:31:29.012Z",
        "updatedAt": "2023-06-22T16:48:48.622Z"
      },
      {
        "code": "AX-4751-1687286989010",
        "createdAt": "2023-06-21T16:31:29.012Z",
        "updatedAt": "2023-06-21T16:31:29.012Z"
      },
      {
        "code": "PJ-5631-1689673089010",
        "createdAt": "2023-06-21T16:31:29.012Z",
        "updatedAt": "2023-06-21T16:31:29.012Z"
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Search Users</h2>
<br/>
Returns a list of users for a search query
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:profile:search`

### URL

<b>POST /user/search</b>

### Request Body

| Parameter | Type   | Description   | Required / Optional |
| --------- | ------ | ------------- | ------------------- |
| query     | string | Search query. | Required            |

### Request Sample (JSON)

```json
{
  "query": "rick"
}
```

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| results   | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "results": [
      {
        "_id": "507f191e810c19729de860ea",
        "approved": true,
        "source": {
          "_id": "507f1f77bcf86cd799439011",
          "firstName": "Rick",
          "middleName": null,
          "lastName": "Asthley",
          "gender": "male",
          "username": "rick_asthley",
          "role": "user",
          "bio": "Grab a straw, because you suck.",
          "designation": "Software Engineer",
          "profilePictureUrl": "https://image.com/url",
          "pronouns": "he/him",
          "verified": true,
          "verifiedDate": "2023-09-09T13:45:52.505Z",
          "customLink": "https://custom.link",
          "followingCount": 250,
          "followerCount": 1058,
          "isPrivate": true,
          "isSubscribed": true,
          "subscriptionTier": "basic",
          "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
          "isBanned": false,
          "isRestricted": false,
          "email": "rick_asthley@example.com",
          "phone": "0000000000",
          "customData": {}
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Block</h2>
<br/>
Block a user
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:social:block:write`

### URL

<b>POST /user/block</b>

### Request Body

| Parameter | Type   | Description                   | Required / Optional |
| --------- | ------ | ----------------------------- | ------------------- |
| target    | string | ID of the user to be blocked. | Required            |

### Request Sample (JSON)

```json
{
  "target": "507f1f77bcf86cd799439011"
}
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Unblock</h2>
<br/>
Unblock a user
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:social:block:write`

### URL

<b>POST /user/unblock</b>

### Request Body

| Parameter | Type   | Description                   | Required / Optional |
| --------- | ------ | ----------------------------- | ------------------- |
| target    | string | ID of the user to be blocked. | Required            |

### Request Sample (JSON)

```json
{
  "target": "507f1f77bcf86cd799439011"
}
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Follow</h2>
<br/>
Follow a user
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:social:follow:write`

### URL

<b>POST /user/follow</b>

### Request Body

| Parameter | Type   | Description                    | Required / Optional |
| --------- | ------ | ------------------------------ | ------------------- |
| target    | string | ID of the user to be followed. | Required            |

### Request Sample (JSON)

```json
{
  "target": "507f1f77bcf86cd799439011"
}
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Unfollow</h2>
<br/>
Unfollow a user
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:social:follow:write`

### URL

<b>POST /user/unfollow</b>

### Request Body

| Parameter | Type   | Description                      | Required / Optional |
| --------- | ------ | -------------------------------- | ------------------- |
| target    | string | ID of the user to be unfollowed. | Required            |

### Request Sample (JSON)

```json
{
  "target": "507f1f77bcf86cd799439011"
}
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>My Followers</h2>
<br/>
Get followers of the current user.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:social:follow:read`

### URL

<b>GET /user/followers</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page.                                | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| records   | array | Array of follower records. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "records": [
      {
        "_id": "507f191e810c19729de860ea",
        "approved": true,
        "source": {
          "_id": "507f1f77bcf86cd799439011",
          "firstName": "Rick",
          "middleName": null,
          "lastName": "Asthley",
          "gender": "male",
          "username": "rick_asthley",
          "role": "user",
          "bio": "Grab a straw, because you suck.",
          "designation": "Software Engineer",
          "profilePictureUrl": "https://image.com/url",
          "pronouns": "he/him",
          "verified": true,
          "verifiedDate": "2023-09-09T13:45:52.505Z",
          "customLink": "https://custom.link",
          "followingCount": 250,
          "followerCount": 1058,
          "isPrivate": true,
          "isSubscribed": true,
          "subscriptionTier": "basic",
          "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
          "isBanned": false,
          "isRestricted": false,
          "email": "rick_asthley@example.com",
          "phone": "0000000000",
          "customData": {}
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>My Follow Requests</h2>
<br/>
Get the list of users that have requested to follow the current user.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:social:follow:read`

### URL

<b>GET /user/follow-requests</b>

### Response Data Parameters

| Parameter | Type  | Description                      |
| --------- | ----- | -------------------------------- |
| records   | array | Array of follow request records. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "records": [
      {
        "_id": "507f191e810c19729de860ea",
        "approved": true,
        "source": {
          "_id": "507f1f77bcf86cd799439011",
          "firstName": "Rick",
          "middleName": null,
          "lastName": "Asthley",
          "gender": "male",
          "username": "rick_asthley",
          "role": "user",
          "bio": "Grab a straw, because you suck.",
          "designation": "Software Engineer",
          "profilePictureUrl": "https://image.com/url",
          "pronouns": "he/him",
          "verified": true,
          "verifiedDate": "2023-09-09T13:45:52.505Z",
          "customLink": "https://custom.link",
          "followingCount": 250,
          "followerCount": 1058,
          "isPrivate": true,
          "isSubscribed": true,
          "subscriptionTier": "basic",
          "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
          "isBanned": false,
          "isRestricted": false,
          "email": "rick_asthley@example.com",
          "phone": "0000000000",
          "customData": {}
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Accept Follow Request</h2>
<br/>
Accept a follow request by ID.
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:social:follow:write`

### URL

<b>PATCH /user/follow-request</b>

### Request Body

| Parameter | Type   | Description             | Required / Optional |
| --------- | ------ | ----------------------- | ------------------- |
| request   | string | ID of the follow entry. | Required            |

### Request Sample (JSON)

```json
{
  "request": "507f1f77bcf86cd799439011"
}
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>My Following</h2>
<br/>
Get the list of users that the current user is following.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:social:follow:read`

### URL

<b>GET /user/following</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page.                                | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| records   | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "records": [
      {
        "_id": "507f191e810c19729de860ea",
        "approved": true,
        "target": {
          "_id": "507f1f77bcf86cd799439011",
          "firstName": "Rick",
          "middleName": null,
          "lastName": "Asthley",
          "gender": "male",
          "username": "rick_asthley",
          "role": "user",
          "bio": "Grab a straw, because you suck.",
          "designation": "Software Engineer",
          "profilePictureUrl": "https://image.com/url",
          "pronouns": "he/him",
          "verified": true,
          "verifiedDate": "2023-09-09T13:45:52.505Z",
          "customLink": "https://custom.link",
          "followingCount": 250,
          "followerCount": 1058,
          "isPrivate": true,
          "isSubscribed": true,
          "subscriptionTier": "basic",
          "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
          "isBanned": false,
          "isRestricted": false,
          "email": "rick_asthley@example.com",
          "phone": "0000000000",
          "customData": {}
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>User Followers</h2>
<br/>
Get followers of a user.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:social:follow:read`

### URL

<b>GET /user/:userId/followers</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page.                                | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter | Type  | Description                |
| --------- | ----- | -------------------------- |
| records   | array | Array of follower records. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "records": [
      {
        "_id": "507f191e810c19729de860ea",
        "approved": true,
        "source": {
          "_id": "507f1f77bcf86cd799439011",
          "firstName": "Rick",
          "middleName": null,
          "lastName": "Asthley",
          "gender": "male",
          "username": "rick_asthley",
          "role": "user",
          "bio": "Grab a straw, because you suck.",
          "designation": "Software Engineer",
          "profilePictureUrl": "https://image.com/url",
          "pronouns": "he/him",
          "verified": true,
          "verifiedDate": "2023-09-09T13:45:52.505Z",
          "customLink": "https://custom.link",
          "followingCount": 250,
          "followerCount": 1058,
          "isPrivate": true,
          "isSubscribed": true,
          "subscriptionTier": "basic",
          "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
          "isBanned": false,
          "isRestricted": false,
          "email": "rick_asthley@example.com",
          "phone": "0000000000",
          "customData": {}
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>User Following</h2>
<br/>
Get the list of users that a user is following.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`delegated:social:follow:read`

### URL

<b>GET /user/:userId/following</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page.                                | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| records   | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "records": [
      {
        "_id": "507f191e810c19729de860ea",
        "approved": true,
        "target": {
          "_id": "507f1f77bcf86cd799439011",
          "firstName": "Rick",
          "middleName": null,
          "lastName": "Asthley",
          "gender": "male",
          "username": "rick_asthley",
          "role": "user",
          "bio": "Grab a straw, because you suck.",
          "designation": "Software Engineer",
          "profilePictureUrl": "https://image.com/url",
          "pronouns": "he/him",
          "verified": true,
          "verifiedDate": "2023-09-09T13:45:52.505Z",
          "customLink": "https://custom.link",
          "followingCount": 250,
          "followerCount": 1058,
          "isPrivate": true,
          "isSubscribed": true,
          "subscriptionTier": "basic",
          "subscriptionExpiry": "2023-09-09T13:45:52.505Z",
          "isBanned": false,
          "isRestricted": false,
          "email": "rick_asthley@example.com",
          "phone": "0000000000",
          "customData": {}
        }
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Delete Follower/Following</h2>
<br/>
Delete a follow entry by ID.
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:social:follow:write`

### URL

<b>DELETE /user/follow-entry</b>

### Request Body

| Parameter | Type   | Description             | Required / Optional |
| --------- | ------ | ----------------------- | ------------------- |
| entry     | string | ID of the follow entry. | Required            |

### Request Sample (JSON)

```json
{
  "entry": "507f1f77bcf86cd799439011"
}
```

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Set Profile Picture</h2>
<br/>
Sets profile picture of a user.
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:profile:write`

### Before You Start

Read more about Profile Pictures [here](https://github.com/shrihari-prakash/liquid/wiki/Features#profile-pictures).

### URL

<b>PATCH /user/profile-picture</b>

### Request Body

| Parameter      | Type | Description | Required / Optional |
| -------------- | ---- | ----------- | ------------------- |
| profilePicture | file | A PNG file. | Required            |

### Request Sample (JSON)

```json
{
  "profile-picture": /<binary>/
}
```

### Response Data Parameters

| Parameter | Type   |
| --------- | ------ |
| signedUrl | string |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "signedUrl": "https://profile-picture.url"
  }
}
```

</details>

<details>
<summary>
<h2>Remove Profile Picture</h2>
<br/>
Deletes profile picture of a user.
</summary>

### Authentication

Requires delegated authentication

### Scope

`delegated:profile:write`

### URL

<b>DELETE /user/profile-picture</b>

### Request Body

NA

### Response Parameters

| Parameter | Type    |
| --------- | ------- |
| ok        | boolean |

### Response Sample

```json
{
  "ok": 1
}
```

</details>
