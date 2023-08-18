## Introduction to scope based access control

Liquid uses a list of permission names (also known as scopes) to determine if a user is authorized to access a specific API / resource. There are a set of default permissions to users at the time of account creation. By default, the scope assigned is `user.delegated.all`, but it can be changed by setting the option `user.account-creation.default-scope` to a comma separated list of scopes you would like to be assigned for a user at the account creation phase. `user.delegated.all` means the user has access to all user level APIs like follow, unfollow, block, unblock and profile edit, but no access to admin level APIs.

[See list of all scopes available in Liquid](https://github.com/shrihari-prakash/liquid/blob/main/src/service/scope-manager/scopes.json)

You can assign additional scopes to users than the ones assigned at the time of account creation by using the `/user/admin-api/access` endpoint. You either need to be a super_admin or you need to have access to the scope `user.admin.access.write` to use this API. Here's a sample request to the endpoint which assigns a user access to some admin APIs:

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

As a general best practice, it is preferrable to assign permissions to users starting with the least privilege and then move up to generic permissions if they need more. Assigning scopes like `*` and `user.admin.all` can give users more permissions than they actually require.

You can remove permissions by sending `status` attribute as false.

## Extending the Scope list

You may have the need for introducing additional scopes to the service. For instance, you might want to introduce a scope called `user.delegated.chat.read` which controls if users can read a chat in your chat microservice. In such cases, additional scopes can be passed to Liquid by using a JSON file that contains the metadata about the scopes.

Here's a sample `scope-extensions.json` file:

```json
[
  {
    "name": "sub-scope",
    "description": "A scope that directly gets attached under *",
    "parent": "*"
  },
  {
    "name": "user.delegated.chat.all",
    "description": "View and manage your chats.",
    "parent": "user.delegated.all"
  },
  {
    "name": "user.delegated.chat.read",
    "description": "View your chat history.",
    "parent": "user.delegated.chat.all"
  },
  {
    "name": "user.delegated.chat.write",
    "description": "Manage your chat history.",
    "parent": "user.delegated.chat.all"
  }
]
```

The `parent` field specifies the heirarchy of permissions.

Once this file is ready, you can extend the Liquid scopes by providing the path to this file in the option `system.scope-extension-file-path`. Note that scope tree is printed by Liquid when you run the service. Check the logs to see if the extended hierarchy is correct.

## Connecting to liquid from other microservices

If your microservices are running on Node.js, you can authenticate your routes by using the [Liquid Node Connector](https://www.npmjs.com/package/liquid-node-connector) package. When you authenticate an user by using `liquidConnector.authenticate(token);`, Liquid returns some important information about the token and the user associated with it.

From this output, you can verify the scope of the token by using the `result.scope` field. It tells you the scopes that the token was authorized for and you can choose to disallow the API call if the scope doesn't include what is required for the API call.

You can get the user associated with the token by inspecting the `result.user` field.

Under the hook, the Liquid Node Connector (LNC) uses the API endpoint `/oauth/introspect` by sending the token in `token` field of the request body to get this information. If your microservice is not running on node, you can use this API to authenticate users from your microservice.