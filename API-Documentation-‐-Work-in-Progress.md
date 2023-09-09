# Admin APIs
Restricted to system admins. Super Admin role has access to all these APIs. To provide access to other users, Super Admin needs to explicitly provide permissions using POST `user/admin-api/access` API. Needs an `authorization_code` grant login.

<details>
<summary>
<h2 style="margin: 0">Access Provisioning</h2>
<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Add or remove scopes in user profiles.
</summary>

### Authentication
Requires delegated authentication.

### Scope
`admin:profile:access:write` (or) role = `super_admin`

### URL
<b>POST /user/admin-api/access</b>

### Request Body

| Parameter | Type | Description | Required / Optional |
| ------------- | ------------- | ------------- | ------------- |
| targets | array | Array of user IDs. | Required |
| targetType | enum(`user`, `client`) | Type of target. | Required |
| scope | array | Array of scope names. See full list [here](https://github.com/shrihari-prakash/liquid/blob/main/src/service/scope-manager/scopes.json) | Required |
| operation | enum(`set`, `add`, `del`) | Specifies the type of modification. | Required |

### Request Sample (JSON)

```json
{
  "targets": [
    "0000000000000"
  ],
  "targetType": "user",
  "scope": [
    "admin:profile:read",
    "admin:profile:write",
  ],
  "operation": "set"
}
```
### Response Parameters
| Parameter | Type | Description |
| ------------- | ------------- | ------------- |
| ok | integer | 0 or 1 |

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
&nbsp;&nbsp;&nbsp;&nbsp;Creates users using a given array of user details.
</summary>

### Authentication
Requires delegated authentication.

### Scope
`admin:profile:create:write`

### URL
<b>POST /user/admin-api/create</b>

### Request Body

| Parameter | Type | Description | Required / Optional |
| ------------- | ------------- | ------------- | ------------- |
| username | string | Username for the user. Contains text, numbers and _ and at least 8 letters | Required |
| firstName | string | First name of the user. | Required |
| lastName | string | Last name of the user. | Required |
| email | string | Email address of the user. | Required |
| password | string | Password for the user. | Required |
| role | string | Role of the user. Target role be ranked less than the user calling the API or must be a super admin. | Optional |
| phoneCountryCode | string | Vaid country code. | Optional |
| phone| string | Phone number of the user. | Optional |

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
| Parameter | Type | Description |
| ------------- | ------------- | ------------- |
| ok | integer | 0 or 1 |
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
&nbsp;&nbsp;&nbsp;&nbsp;List users in the system.
</summary>

### Authentication
Requires delegated authentication.

### Scope
`admin:profile:read`

### URL
<b>GET /user/admin-api/list</b>

### Query Parameters

| Parameter  | Type | Description  | Required / Optional |
| ------------- | ------------- | ------------- | ------------- |
| limit | integer | Records per page | Optional |
| offset | integer |`_id` field of last record in the previous page. | Optional |

### Response Data Parameters
| Parameter  | Type | Description  |
| ------------- | ------------- | ------------- |
| users | array | Array of users. |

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
        "varifiedDate": "2023-09-09T13:45:52.505Z",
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
&nbsp;&nbsp;&nbsp;&nbsp;Get information about a user from their ID.
</summary>

### Authentication
Requires delegated authentication.

### Scope
`admin:profile:read`

### URL
<b>GET /user/admin-api/user-info</b>

### Query Parameters

| Parameter  | Type | Description  | Required / Optional |
| ------------- | ------------- | ------------- | ------------- |
| targets | string | Comma separated list of user IDs | Required |

### Response Data Parameters
| Parameter  | Type | Description  |
| ------------- | ------------- | ------------- |
| users | array | Array of users. |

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
        "varifiedDate": "2023-09-09T13:45:52.505Z",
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
&nbsp;&nbsp;&nbsp;&nbsp;Creates users using a given array of user details.
</summary>

### Authentication
Requires delegated authentication.

### Scope
* `admin:profile:create:write`
* `admin:profile:sensitive:extreme:write`
* `admin:profile:sensitive:high:write`
* `admin:profile:sensitive:medium:write`
* `admin:profile:sensitive:low:write`

### Special Instructions
Adjust the editable fields for the system using option `admin-api.user.profile.editable-fields`. Grant level of edit sensitivity using scopes `admin:profile:sensitive:<sensitivity-level>:write`

### URL
<b>POST /user/admin-api/create</b>

### Request Body

| Parameter | Type | Description | Required / Optional |
| ------------- | ------------- | ------------- | ------------- |
| target | string | `_id` of the user. | Required |
| username | string | Username for the user. Contains text, numbers and _ and at least 8 letters | Required |
| firstName | string | First name of the user. | Required |
| lastName | string | Last name of the user. | Required |
| email | string | Email address of the user. | Required |
| password | string | Password for the user. | Required |
| role | string | Role of the user. Target role be ranked less than the user calling the API or must be a super admin. | Optional |
| phoneCountryCode | string | Vaid country code. | Optional |
| phone| string | Phone number of the user. | Optional |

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
| Parameter | Type | Description |
| ------------- | ------------- | ------------- |
| ok | integer | 0 or 1 |

### Response Sample
```json
{
  "ok": 1
}
```
</details>