> **Note**
> This page is still work in progress.

# Admin APIs

Restricted to system admins. Super Admin role has access to all these APIs. To provide access to other users, Super Admin needs to explicitly provide permissions using POST `user/admin-api/access` API. Needs an `authorization_code` grant login.

<details>
<summary>
<h2 style="margin: 0">Access Provisioning</h2>
<br/>
Add or remove scopes in user profiles.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:access:write` (or) role = `super_admin`

### Before You Start

Read more about access control [here](https://github.com/shrihari-prakash/liquid/wiki/Understanding-Access-Control-and-Integrating-with-Other-Microservices).

### URL

<b>POST /user/admin-api/access</b>

### Request Body

| Parameter  | Type                      | Description                                                                                                                            | Required / Optional |
| ---------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| targets    | array                     | Array of user IDs.                                                                                                                     | Required            |
| targetType | enum(`user`, `client`)    | Type of target.                                                                                                                        | Required            |
| scope      | array                     | Array of scope names. See full list [here](https://github.com/shrihari-prakash/liquid/blob/main/src/service/scope-manager/scopes.json) | Required            |
| operation  | enum(`set`, `add`, `del`) | Specifies the type of modification.                                                                                                    | Required            |

### Request Sample (JSON)

```json
{
  "targets": ["0000000000000"],
  "targetType": "user",
  "scope": ["admin:profile:read", "admin:profile:write"],
  "operation": "set"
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
<h2>Create Users</h2>
<br/>
Creates users using a given array of user details.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:create:write`

### URL

<b>POST /user/admin-api/create</b>

### Request Body (Array Skeleton)

| Parameter        | Type   | Description                                                                                          | Required / Optional |
| ---------------- | ------ | ---------------------------------------------------------------------------------------------------- | ------------------- |
| username         | string | Username for the user. Contains text, numbers and \_ and at least 8 letters                          | Required            |
| firstName        | string | First name of the user.                                                                              | Required            |
| lastName         | string | Last name of the user.                                                                               | Required            |
| email            | string | Email address of the user.                                                                           | Required            |
| password         | string | Password for the user.                                                                               | Required            |
| role             | string | Role of the user. Target role be ranked less than the user calling the API or must be a super admin. | Optional            |
| phoneCountryCode | string | Valid country code.                                                                                  | Optional            |
| phone            | string | Phone number of the user.                                                                            | Optional            |

### Request Sample (JSON)

```json
[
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
]
```

### Response Parameters

| Parameter     | Type    | Description              |
| ------------- | ------- | ------------------------ |
| ok            | integer | 0 or 1                   |
| insertedCount | integer | Number of users created. |

### Response Sample

```json
{
  "ok": 1,
  "insertedCount": 1
}
```

</details>

<details>
<summary>
<h2>List Users</h2>
<br/>
List users in the system.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:read`

### URL

<b>GET /user/admin-api/list</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page                                 | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| users     | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "users": [
      {
        "_id": "0000000000000",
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
        "phone": "0000000000"
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Get User Info</h2>
<br/>
Get information about a user from their ID.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:read`

### URL

<b>GET /user/admin-api/user-info</b>

### Query Parameters

| Parameter | Type   | Description                      | Required / Optional |
| --------- | ------ | -------------------------------- | ------------------- |
| targets   | string | Comma separated list of user IDs | Required            |

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| users     | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "users": [
      {
        "_id": "0000000000000",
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
        "phone": "0000000000"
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
Creates users using a given array of user details.
</summary>

### Authentication

Requires delegated authentication.

### Scope

- `admin:profile:create:write`
- `admin:profile:sensitive:extreme:write`
- `admin:profile:sensitive:high:write`
- `admin:profile:sensitive:medium:write`
- `admin:profile:sensitive:low:write`

### Before You Start

Adjust the editable fields for the system using option `admin-api.user.profile.editable-fields`.

If you want to be more granular about the field write access per person, they can be granted specifically scopes that allow editing a field that lies in a particular sensitivity level. Fields are typically categorised into 4 categories according to how sensitive they are:

- **Extreme sensitive fields**: scope, deleted, deletedDate
- **High sensitive fields**: username, password, role, verified, addressLine1, addressLine2, city, country, pincode
- **Medium Sensitive Fields**: email, emailVerified, phone, phoneVerified, secondaryPhone, secondaryPhoneVerified, credits
- **Low Sensitive Fields**: firstName, middleName, lastName, gender, preferredLanguage, designation, bio, customLink, pronouns, organization

Once you have identified the level of write access you want to provide a user, you can provide them the respective scope in the format`admin:profile:sensitive:<sensitivity-level>:write`. Note that sensitivity extreme does not immediately grant access to sensitivity low, medium and high. Sensitivity levels have to be provided for all required levels.

By default, Liquid does not allow editing anything before assigning the sensitivity scopes.

When editing roles, the role sent in the body should be of less priority in ranking than the user that is requesting the API unless the requesting user is a super_admin. For instance, a user with role ‘user’ cannot make someone an ‘admin’.

### URL

<b>PATCH /user/admin-api/user</b>

### Request Body

| Parameter        | Type   | Description                                                                 | Required / Optional |
| ---------------- | ------ | --------------------------------------------------------------------------- | ------------------- |
| target           | string | `_id` of the user.                                                          | Required            |
| username         | string | Username for the user. Contains text, numbers and \_ and at least 8 letters | Required            |
| firstName        | string | First name of the user.                                                     | Required            |
| lastName         | string | Last name of the user.                                                      | Required            |
| email            | string | Email address of the user.                                                  | Required            |
| password         | string | Password for the user.                                                      | Required            |
| role             | string | Role of the user.                                                           | Optional            |
| phoneCountryCode | string | Valid country code.                                                         | Optional            |
| phone            | string | Phone number of the user.                                                   | Optional            |

### Request Sample (JSON)

```json
[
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
]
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
<h2>Get Editable Fields</h2>
<br/>
Get the field names you can edit while using <b>PATCH /user/admin-api/user</b>.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:configuration:read`

### URL

<b>POST /user/admin-api/create</b>

### Response Data Parameters

| Parameter      | Type  | Description                                            |
| -------------- | ----- | ------------------------------------------------------ |
| editableFields | array | Array of fields that are editable by the current user. |

### Response Sample

```json
{
  "data": {
    "editableFields": ["string"]
  }
}
```

</details>

<details>
<summary>
<h2>Ban User</h2>
<br/>
Suspend a user from logging into Liquid.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:ban:write`

### URL

<b>POST /user/admin-api/ban</b>

### Response Data Parameters

| Parameter | Type    | Description                                 |
| --------- | ------- | ------------------------------------------- |
| target    | array   | `_id` of the user to be banned or unbanned. |
| state     | boolean | Ban status.                                 |

### Request Sample

```json
{
  "target": "0000000000000",
  "state": true
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Restrict User</h2>
<br/>
Marks a user as restricted.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:restrict:write`

### URL

<b>POST /user/admin-api/restrict</b>

### Response Data Parameters

| Parameter | Type    | Description                                         |
| --------- | ------- | --------------------------------------------------- |
| target    | array   | `_id` of the user to be restricted or unrestricted. |
| state     | boolean | Ban status.                                         |

### Request Sample

```json
{
  "target": "0000000000000",
  "state": true
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Verify User</h2>
<br/>
Marks a user as verified.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:verifications:write`

### URL

<b>POST /user/admin-api/verify</b>

### Response Data Parameters

| Parameter | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| target    | array   | `_id` of the user to be verified or unverified. |
| state     | boolean | Ban status.                                     |

### Request Sample

```json
{
  "target": "0000000000000",
  "state": true
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Update User Credits</h2>
<br/>
Update credits of a user. Credits are usually similar to virtual money that you can use for controlling paid features. You can also use this as a reward points system.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:profile:credits:write`

### Special Instructions

- Adjust the number of credits that a user has while signing up using the option `user.account-creation.initial-credit-count`.

### URL

<b>POST /user/admin-api/credits</b>

### Response Data Parameters

| Parameter | Type                                  | Description                                     |
| --------- | ------------------------------------- | ----------------------------------------------- |
| target    | array                                 | `_id` of the user to be verified or unverified. |
| operation | enum(`increment`, `decrement`, `set`) | Operation to be performed on the credit value.  |

### Request Sample

```json
{
  "target": "6291396efe7079829e49b723",
  "operation": "increment",
  "value": 50
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

# Client APIs

Accessible by `client_credentials` grant. Usually accessed by other microservices in your system.

<details>
<summary>
<h2 style="margin: 0">Access Provisioning</h2>
<br/>
Add or remove scopes in user profiles.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:access:write`

### Before You Start

Read more about access control [here](https://github.com/shrihari-prakash/liquid/wiki/Understanding-Access-Control-and-Integrating-with-Other-Microservices).

### URL

<b>POST /user/client-api/access</b>

### Request Body

| Parameter  | Type                      | Description                                                                                                                            | Required / Optional |
| ---------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| targets    | array                     | Array of user IDs.                                                                                                                     | Required            |
| targetType | enum(`user`, `client`)    | Type of target.                                                                                                                        | Required            |
| scope      | array                     | Array of scope names. See full list [here](https://github.com/shrihari-prakash/liquid/blob/main/src/service/scope-manager/scopes.json) | Required            |
| operation  | enum(`set`, `add`, `del`) | Specifies the type of modification.                                                                                                    | Required            |

### Request Sample (JSON)

```json
{
  "targets": ["0000000000000"],
  "targetType": "user",
  "scope": ["admin:profile:read", "admin:profile:write"],
  "operation": "set"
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
<h2>Create Users</h2>
<br/>
Creates users using a given array of user details.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:create:write`

### URL

<b>POST /user/client-api/create</b>

### Request Body

| Parameter        | Type   | Description                                                                                          | Required / Optional |
| ---------------- | ------ | ---------------------------------------------------------------------------------------------------- | ------------------- |
| username         | string | Username for the user. Contains text, numbers and \_ and at least 8 letters                          | Required            |
| firstName        | string | First name of the user.                                                                              | Required            |
| lastName         | string | Last name of the user.                                                                               | Required            |
| email            | string | Email address of the user.                                                                           | Required            |
| password         | string | Password for the user.                                                                               | Required            |
| role             | string | Role of the user. Target role be ranked less than the user calling the API or must be a super admin. | Optional            |
| phoneCountryCode | string | Valid country code.                                                                                  | Optional            |
| phone            | string | Phone number of the user.                                                                            | Optional            |

### Request Sample (JSON)

```json
[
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
]
```

### Response Parameters

| Parameter     | Type    | Description              |
| ------------- | ------- | ------------------------ |
| ok            | integer | 0 or 1                   |
| insertedCount | integer | Number of users created. |

### Response Sample

```json
{
  "ok": 1,
  "insertedCount": 1
}
```

</details>

<details>
<summary>
<h2>List Users</h2>
<br/>
List users in the system.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:read`

### URL

<b>GET /user/client-api/list</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page                                 | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| users     | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "users": [
      {
        "_id": "0000000000000",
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
        "phone": "0000000000"
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Get User Info</h2>
<br/>
Get information about a user from their ID.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:read`

### URL

<b>GET /user/client-api/user-info</b>

### Query Parameters

| Parameter | Type   | Description                      | Required / Optional |
| --------- | ------ | -------------------------------- | ------------------- |
| targets   | string | Comma separated list of user IDs | Required            |

### Response Data Parameters

| Parameter | Type  | Description     |
| --------- | ----- | --------------- |
| users     | array | Array of users. |

### Response Sample

```json
{
  "ok": 1,
  "data": {
    "users": [
      {
        "_id": "0000000000000",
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
        "phone": "0000000000"
      }
    ]
  }
}
```

</details>

<details>
<summary>
<h2>Ban User</h2>
<br/>
Suspend a user from logging into Liquid.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:ban:write`

### URL

<b>POST /user/client-api/ban</b>

### Response Data Parameters

| Parameter | Type    | Description                                 |
| --------- | ------- | ------------------------------------------- |
| target    | array   | `_id` of the user to be banned or unbanned. |
| state     | boolean | Ban status.                                 |

### Request Sample

```json
{
  "target": "0000000000000",
  "state": true
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Restrict User</h2>
<br/>
Marks a user as restricted.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:restrict:write`

### URL

<b>POST /user/client-api/restrict</b>

### Response Data Parameters

| Parameter | Type    | Description                                         |
| --------- | ------- | --------------------------------------------------- |
| target    | array   | `_id` of the user to be restricted or unrestricted. |
| state     | boolean | Ban status.                                         |

### Request Sample

```json
{
  "target": "0000000000000",
  "state": true
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Update User Credits</h2>
<br/>
Update credits of a user. Credits are usually similar to virtual money that you can use for controlling paid features. You can also use this as a reward points system.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:profile:credits:write`

### Special Instructions

- Adjust the number of credits that a user has while signing up using the option `user.account-creation.initial-credit-count`.

### URL

<b>POST /user/client-api/credits</b>

### Response Data Parameters

| Parameter | Type                                  | Description                                     |
| --------- | ------------------------------------- | ----------------------------------------------- |
| target    | array                                 | `_id` of the user to be verified or unverified. |
| operation | enum(`increment`, `decrement`, `set`) | Operation to be performed on the credit value.  |

### Request Sample

```json
{
  "target": "6291396efe7079829e49b723",
  "operation": "increment",
  "value": 50
}
```

### Response Sample

```json
{
  "ok": 1
}
```

</details>

<details>
<summary>
<h2>Read Block Status</h2>
<br/>
Check if a given source user has blocked the target user.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:social:block:read`

### URL

<b>GET /user/client-api/block-status</b>

### Query Parameters

| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| source    | string | `_id` of the source user. |
| target    | string | `_id` of the target user. |

### Response Data Parameters

| Parameter | Type    | Description                                           |
| --------- | ------- | ----------------------------------------------------- |
| blocked   | boolean | Specifies if the source user blocked the target user. |

### Response Sample

```json
{
  "data": {
    "blocked": true
  }
}
```

</details>

<details>
<summary>
<h2>Read Follow Status</h2>
<br/>
Check if a given source user is following the target user.
</summary>

### Authentication

Requires client authentication.

### Scope

`client:social:follow:read`

### URL

<b>GET /user/client-api/follow-status</b>

### Query Parameters

| Parameter | Type   | Description               |
| --------- | ------ | ------------------------- |
| source    | string | `_id` of the source user. |
| target    | string | `_id` of the target user. |

### Response Data Parameters

| Parameter | Type    | Description                                                |
| --------- | ------- | ---------------------------------------------------------- |
| following | boolean | Specifies if the source user is following the target user. |

### Response Sample

```json
{
  "data": {
    "following": true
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

Requires client authentication.

### Scope

`client:social:follow:read`

### URL

<b>GET /user/client-api/followers</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| target    | integer | `_id` of the user.                               | Optional            |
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
        "_id": "1111111111111",
        "approved": true,
        "source": {
          "_id": "0000000000000",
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
          "phone": "0000000000"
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

Requires client authentication.

### Scope

`client:social:follow:read`

### URL

<b>GET /user/client-api/following</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| target    | integer | `_id` of the user.                               | Optional            |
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
        "_id": "1111111111111",
        "approved": true,
        "target": {
          "_id": "0000000000000",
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
          "phone": "0000000000"
        }
      }
    ]
  }
}
```

</details>

# Delegated / General Use APIs

Usually accessible by `authorization_code` grant. Users typically have permissions to access all these APIs at the time of account creation.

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

### Request Sample (JSON)

```json
[
  {
    "username": "john_doe",
    "email": "user@example.com",
    "password": "$uper&ecurePassw0rd"
  }
]
```

### Response Data Parameters

| Parameter | Type   | Description      |
| --------- | ------ | ---------------- |
| user      | object | The user details |

### Response Sample

```json
{
  "data": {
    "user": {
      "_id": "0000000000000",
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
      "isFollowing": true,
      "requested": true
    }
  }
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
