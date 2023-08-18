## Introduction to scope based access control

Liquid uses a list of permission names (also known as scope) to determine if a user is authorized to access a specific API / resource. There are a set of default permissions to users at the time of account creation. By default, the scope assigned is `user.delegated.all`, but it can be changed by setting the option `user.account-creation.default-scope` to a comma separated list of scopes you would like to be assigned for a user at the account creation phase. `user.delegated.all` means the user has access to all user level APIs like follow, unfollow, block, unblock and profile edit, but no access to admin level APIs.

[Here's a list of all scopes present in Liquid by default.](https://github.com/shrihari-prakash/liquid/blob/main/src/service/scope-manager/scopes.json)

When you first setup liquid, you can assign scopes to other users by using the `/user/admin-api/access` end point. Here's a sample request to the endpoint which assigns a user access to some admin APIs:

Request:

```
POST https://liquid-host/user/admin-api/access
```

Body:

```json
{
  "targets": ["list", "of", "user", "ids"],
  "targetType": "user",
  "scope": ["user.admin.profile.all", "user.admin.profile.ban.write", "user.admin.client.write"],
  "status": true
}
```

The above request provides an user permissions to edit other user's profile info, ban other users in the system and create OAuth clients that can access client APIs. `targetType` can be either `user` or `client` which means it is also possible to assign scopes to OAuth clients.

You can remove permissions by sending `status` attribute as false.