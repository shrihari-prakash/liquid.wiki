## Introduction to scope based access control

Liquid uses a list of permission names (also known as scopes) to determine if a user is authorized to access a specific API / resource. There is a set of default permissions assigned to users at the time of account creation. By default, the scope assigned is `delegated:all`, but it can be changed by setting the option `user.account-creation.default-scope` to a comma separated list of scopes you would like to be assigned for a user at the time of account creation. This does not affect any of the existing accounts. `delegated:all` means the user has access to all user level APIs like follow, unfollow, block, unblock and profile edit, but no access to admin level APIs.

[See list of all scopes available in Liquid](https://github.com/shrihari-prakash/liquid/blob/main/src/service/scope-manager/scopes.json)

You can assign additional scopes to users than the ones assigned at the time of account creation by using the `/user/admin-api/access` endpoint. You either need to be a super_admin or you need to have access to the scope `admin:profile:access:write` to use this API. Here's a sample request to the endpoint which assigns a user access to some admin APIs:

Request:

```
POST https://liquid-host/user/admin-api/access
```

Body:

```json
{
  "targets": ["list", "of", "user", "ids"],
  "targetType": "user",
  "scope": ["admin:profile:all", "admin:profile:ban:write", "admin:profile:credits:write"],
  "operation": "set"
}
```

The above request provides an user permissions to edit other user's profile info, ban other users in the system and create OAuth clients that can access client APIs. `targetType` can be either `user` or `client` which means it is also possible to assign scopes to OAuth clients. Use operations `del` or `add` for more granular control.

> ⚠ WARNING: As a general best practice, it is preferrable to assign permissions to users starting with the least privilege and then move up to more generic permissions if they need more. Assigning scopes like `*` and `admin:all` can give users more permissions than they actually require and can be catastrophic. Don't shoot yourself in the foot.

You can remove permissions by sending `status` attribute as false.

## Extending the Scope list

If you have the need to add some additional scopes in the service, which you probably will (for instance, you might want to introduce a scope called `delegated:chat:read` which controls if users can read a chat in your chat microservice), you can do so by passing to Liquid a JSON file that contains the metadata about the new scopes.

Here's a sample `scope-extensions.json` file:

```json
[
  {
    "name": "sub-scope",
    "description": "A scope that directly gets attached under *",
    "parent": "*"
  },
  {
    "name": "delegated:chat:all",
    "description": "View and manage your chats.",
    "parent": "delegated:all"
  },
  {
    "name": "delegated:chat:read",
    "description": "View your chat history.",
    "parent": "delegated:chat:all"
  },
  {
    "name": "delegated:chat:write",
    "description": "Manage your chat history.",
    "parent": "delegated:chat:all"
  }
]
```

The `parent` field specifies the hierarchy of permissions. In this case, if a user is assigned `delegated:chat:all`, they implicitly have the permissions `delegated:chat:read` and `delegated:chat:write`.

Once this file is ready, you can extend the Liquid scopes by providing the path to this file in the option `system.scope-extension-file-path`. Note that scope tree is printed by Liquid when you run the service. Check the logs to see if the extended hierarchy is as indented.

## Connecting to liquid from other microservices

If the microservices that need to use Liquid as an auth service are running on Node.js, you can authenticate your routes by using the [Liquid Node Authenticator](https://www.npmjs.com/package/liquid-node-authenticator) package.

When you authenticate a user by using `liquidAuthenticator.authenticate(token);`, Liquid returns some important information about the token and the user associated with it.

You can verify the scope of the token by using the `result.scope` field of the `authenticate` result. You can choose to disallow the API call if the scope field doesn't include what is required for the API call. 

The scope field tells you only the list of scopes that were authorized for the token. It is not an exhaustive list of all sub scopes. It is your responsibility to determine if a user has permissions to the requested scope by iterating to the parent scope if the scope field does not contain the permission you expect.

For instance, a user might have permissions for `delegated:chat:all`, it is up to you to assume in your chat write API that the user also has permissions to `delegated:chat:write`.

Here's a sample implementation in JavaScript to check if a scope is allowed in the list of scopes:

```js
let scopes = [
  {
    "name": "delegated:chat:all",
    "description": "View and manage your chats.",
    "parent": "delegated:all"
  },
  {
    "name": "delegated:chat:read",
    "description": "View your chat history.",
    "parent": "delegated:chat:all"
  },
  {
    "name": "delegated:chat:write",
    "description": "Manage your chat history.",
    "parent": "delegated:chat:all"
  }
]

scopes = scopes.reduce((scopes, scope) => Object.assign(scopes, { [scope.name]: scope }), {});

function isScopeAllowed(scope, allowedScopes) {
  const scopeObject = scopes[scope];
  if (!scopeObject) {
    return false;
  }
  if (allowedScopes.includes(scopeObject.name) || allowedScopes.includes(scopeObject.parent)) {
    return true;
  } else if (scopeObject.parent) {
    return isScopeAllowed(scopeObject.parent, allowedScopes);
  } else {
    return false;
  }
}

console.log(
  isScopeAllowed("delegated:chat:read", ["delegated:chat:all"])
); // true

```

You can get the user associated with the token by inspecting the `result.user` field.

Under the hood, Liquid Node Connector (LNC) uses the API endpoint `/oauth/introspect` by sending the token in `token` field of the request body to get this information. If your microservice is not running on node, you can use this API to authenticate users from your microservice.