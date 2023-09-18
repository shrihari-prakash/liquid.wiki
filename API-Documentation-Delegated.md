> **Note**
> This page is still work in progress.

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
