# Introducing Liquid Nitrogen!
To take administrative actions like managing users, connected apps and permissions, it is recommended that you use [The Nitrogen Project](https://github.com/shrihari-prakash/nitrogen) instead of rolling your own admin management portal. Nitrogen seamlessly connects with any Liquid instance with minimal configuration and uses the same administrative APIs under the hood.

If you still want to use the admin APIs for some reason, all of them are documented in this page.

![Liquid Nitrogen](https://github.com/shrihari-prakash/nitrogen/raw/main/images/banner.png)
 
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
  "targets": ["507f1f77bcf86cd799439011"],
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
<h2>Create Application</h2>
<br/>
Creates an application client.
</summary>

### Authentication

Requires delegated authentication.

### Scope

* `admin:system:internal-client:write`
* `admin:system:external-client:write`

### URL

<b>POST /client/admin-api/create</b>

### Request Body (Array Skeleton)

| Parameter    | Type                                                                         | Description                              | Required / Optional |
| ------------ | ---------------------------------------------------------------------------- | ---------------------------------------- | ------------------- |
| id           | string                                                                       | ID of the client.                        | Required            |
| grants       | array[enum(client_credentials, authorization_code, refresh_token, password)] | Grants allowed for the client            | Required            |
| redirectUris | array                                                                        | Redirect URIs authorized for the client. | Required            |
| secret       | string                                                                       | The client secret.                       | Required            |
| role         | enum(internal_client, external_client)                                       | Role of the client.                      | Required            |
| scope        | array                                                                        | Array of scope                           | Required            |
| displayName  | string                                                                       | Display name of the client.              | Required            |

### Request Sample (JSON)

```json
[
  {
    "id": "external_client",
    "grants": ["client_credentials"],
    "redirectUris": ["https://redirect.uri"],
    "secret": "super-secure-client-secret",
    "role": "external_client",
    "scope": ["client:profile:read", "client:social:all"],
    "displayName": "My External Client"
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
<h2>Update Application</h2>
<br/>
Updates an application client.
</summary>

### Authentication

Requires delegated authentication.

### Scope

* `admin:system:internal-client:write`
* `admin:system:external-client:write`

### URL

<b>PATCH /client/admin-api/update</b>

### Request Body

| Parameter    | Type                                                                         | Description                              | Required / Optional |
| ------------ | ---------------------------------------------------------------------------- | ---------------------------------------- | ------------------- |
| target       | string                                                                       | DBID of the client.                      | Required            |
| id           | string                                                                       | ID of the client.                        | Required            |
| grants       | array[enum(client_credentials, authorization_code, refresh_token, password)] | Grants allowed for the client            | Required            |
| redirectUris | array                                                                        | Redirect URIs authorized for the client. | Required            |
| secret       | string                                                                       | The client secret.                       | Required            |
| role         | enum(internal_client, external_client)                                       | Role of the client.                      | Required            |
| scope        | array                                                                        | Array of scope                           | Required            |
| displayName  | string                                                                       | Display name of the client.              | Required            |

### Request Sample (JSON)

```json
{
  "target: "507f1f77bcf86cd799439011"
  "id": "external_client",
  "grants": ["client_credentials"],
  "redirectUris": ["https://redirect.uri"],
  "secret": "super-secure-client-secret",
  "role": "external_client",
  "scope": ["client:profile:read", "client:social:all"],
  "displayName": "My External Client"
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
<h2>Delete Application</h2>
<br/>
Deletes an application client.
</summary>

### Authentication

Requires delegated authentication.

### Scope

* `admin:system:internal-client:delete`
* `admin:system:external-client:delete`

### URL

<b>DELETE /client/admin-api/delete</b>

### Request Body

| Parameter    | Type                                                                         | Description                              | Required / Optional |
| ------------ | ---------------------------------------------------------------------------- | ---------------------------------------- | ------------------- |
| target       | string                                                                       | DBID of the client.                      | Required            |

### Request Sample (JSON)

```json
{
  "target: "507f1f77bcf86cd799439011"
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
<h2>List Applications</h2>
<br/>
List applications/clients in the system.
</summary>

### Authentication

Requires delegated authentication.

### Scope

`admin:system:client:read`

### URL

<b>GET /client/admin-api/list</b>

### Query Parameters

| Parameter | Type    | Description                                      | Required / Optional |
| --------- | ------- | ------------------------------------------------ | ------------------- |
| limit     | integer | Records per page                                 | Optional            |
| offset    | integer | `_id` field of last record in the previous page. | Optional            |

### Response Data Parameters

| Parameter    | Type  | Description            |
| ------------ | ----- | ---------------------- |
| applications | array | Array of applications. |

### Response Sample

```json
{
  "ok": 1,
  "data": [
    {
      "id": "external_client",
      "grants": ["client_credentials"],
      "redirectUris": ["https://redirect.uri"],
      "secret": "super-secure-client-secret",
      "role": "external_client",
      "scope": ["client:profile:read", "client:social:all"],
      "displayName": "My External Client"
    }
  ]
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
Updates a user's profile details.
</summary>

### Authentication

Requires delegated authentication.

### Scope

- `admin:profile:write`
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

<b>PATCH /user/admin-api/update</b>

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
<h2>Update User Custom Data</h2>
<br/>
Updates a user's custom data.
</summary>

### Authentication

Requires delegated authentication.

### Scope

- `admin:profile:custom-data:write`

### Before You Start

Read about custom data [here](https://github.com/shrihari-prakash/liquid/wiki/Features#custom-user-data)

### URL

<b>PUT /user/admin-api/update</b>

### Request Body

| Parameter        | Type   | Description                                                                 | Required / Optional |
| ---------------- | ------ | --------------------------------------------------------------------------- | ------------------- |
| target           | string | `_id` of the user.                                                          | Required            |
| customData       | object | JSON data object                                                            | Required            |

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

### Request Body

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

### Request Body

| Parameter | Type    | Description                                 |
| --------- | ------- | ------------------------------------------- |
| target    | array   | `_id` of the user to be banned or unbanned. |
| state     | boolean | Ban status.                                 |

### Request Sample

```json
{
  "target": "507f1f77bcf86cd799439011",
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

### Request Body

| Parameter | Type    | Description                                         |
| --------- | ------- | --------------------------------------------------- |
| target    | array   | `_id` of the user to be restricted or unrestricted. |
| state     | boolean | Ban status.                                         |

### Request Sample

```json
{
  "target": "507f1f77bcf86cd799439011",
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

### Request Body

| Parameter | Type    | Description                                     |
| --------- | ------- | ----------------------------------------------- |
| target    | array   | `_id` of the user to be verified or unverified. |
| state     | boolean | Ban status.                                     |

### Request Sample

```json
{
  "target": "507f1f77bcf86cd799439011",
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

### Request Body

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
<h2>Get Invite Codes</h2>
<br/>
Retrieves invite codes for a user.
</summary>

### Authentication

Requires a delegated authentication

### Scope

`admin:social:invite-code:read`

### URL

<b>GET /user/admin-api/invite-codes</b>

### Before You Start

Read more about the Invite-Only system [here](https://github.com/shrihari-prakash/liquid/wiki/Features#invite-only-mode).

### Query Parameters

| Parameter | Type  | Description                                                                                          |
| --------- | ----- | ---------------------------------------------------------------------------------------------------- |
| target    | array | Array of invite codes. Absence of `targetId` parameter in objects means the invite code is not used. |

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
