For most parts, you should be able to get a good idea about Liquid features just by looking at the API Documentation section. But there are a few features that might require a little more support to get started with. Here are a few of them:

# Two-Factor Authentication:

Two factor authentication can greatly improve user account security. When logging in, 2FA logic sends a 6 digit code to the email ID of the user. This code needs to be entered on the next screen to login successfully.

To allow users to enable two factor authentication, enable the option `2fa.email.enabled`. If you want to enfore all users to complete a two factor authentication challenge while logging in, enable the option `2fa.email.enforce` in addition to enabling `2fa.email.enabled`.

Note that this feature requires email features to be configured. See configurations starting with `email.`, `sendgrid.` and `nodemailer.`

# Invite-Only Mode:

Using the optional invite-only sign-up feature can be an effective way to create virality because it encourages existing users to invite their network to join the product. This also doubles as a spam account prevention system by ensuring a controlled userbase growth.

## Enabling Invite-Only mode:

For the very first user who will not have any invite code to signup but will invite other users, enable option `user.account-creation.force-generate-invite-codes`. This will enable invite code generation but will not require any invitation code to sign up. After some invite codes are generated, you can turn on the invite only feature by enabling option `user.account-creation.enable-invite-only`. This will require an invitation code for any user signing up into the system.

## Retrieving invite codes:

The [`GET` `/user/invite-codes`](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Delegated#get-invite-codes) API can be used to retrieve and display invite codes of a user.

## Controlling invite codes per person:

To control the number of invite codes generated per user during signup, adjust the option `user.account-creation.invites-per-person`.

## Spam prevention by throttling invite code availability:

It is possible to prevent the retrieval of invite codes for a user for a specified amount of time from the time of account creation. This is particularly useful if you want people to invite other people to your system only after they have been a member for a few days. To enable this feature, set the option `user.account-creation.invite-code-availability-window` to the desired number of seconds to be elapsed since account creation.

# Profile Pictures:

The Profile pictures feature usually requires an Amazon S3 or any S3 compatible storage system like Cloudflare R2.

See the profile pictures API documentation [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Delegated#set-profile-picture).

## Enabling profile picture usage:

1. Enable the option `privilege.can-use-profile-picture-apis`.
2. Enable the option `privilege.can-use-cloud-storage`.
3. Set the options `s3.endpoint`, `s3.access-key-id`, `s3.access-key-secret` and `s3.bucket-name`.

## Size restrictions:

By default, the max size of the profile picture is set to `500KB`. This can be changed by changing the option `user.profile-picture.max-file-size`. The size of the file should be provided in bytes.

# Updating User Fields

Liquid provides granular control on who can change what fields of a user.

## For delegated users

When fields are changed by a user themselves, it is possible to control which fields they can edit by listing the editable fields in the option `user.profile.editable-fields`.

## For admin users

When fields are updated by admins, the process is much more sophisticated:

Before you start, give your admins the permissions `admin:profile:read`, `admin:profile:write` and `admin:configuration:read`. Adjust the editable fields for admins by using option `admin-api.user.profile.editable-fields`.

If you want to be more granular about the field write access per person, they can be granted specifically scopes that allow editing a field that lies in a particular sensitivity level. Fields are typically categorised into 4 categories according to how sensitive they are:

- **Extreme sensitive fields**: scope, deleted, deletedDate
- **High sensitive fields**: username, password, role, verified, addressLine1, addressLine2, city, country, pincode
- **Medium Sensitive Fields**: email, emailVerified, phone, phoneVerified, secondaryPhone, secondaryPhoneVerified, credits
- **Low Sensitive Fields**: firstName, middleName, lastName, gender, preferredLanguage, designation, bio, customLink, pronouns, organization

Once you have identified the level of write access you want to provide a user, you can provide them the respective scope in the format `admin:profile:sensitive:<sensitivity-level>:write`. Note that sensitivity extreme does not immediately grant access to sensitivity low, medium and high. Sensitivity levels have to be provided for all required levels.

By default, Liquid does not allow editing anything before assigning the sensitivity scopes.

When editing roles, the role sent in the body should be of less priority in ranking than the user that is requesting the API unless the requesting user is a super_admin. For instance, a user with role ‘user’ cannot make someone an ‘admin’.

# Custom User Data:

If the set of pre-defined fields is not enough for your use case, it is possible to add your own custom data to a user. Think of it like a small JSON storage where you can store things like a user's theme choice, onboarding status, or their address details. Quite literally anything you can think of. The [PUT custom-data](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Admin#update-user-custom-data) can be used to do this.

It is recommended that you do not store any secrets / sensitive data here. If you do plan on storing such things, try to encrypt them before storing them to `customData`.

> NOTE: Updating a user's custom data will overwrite any previous customData that is present.