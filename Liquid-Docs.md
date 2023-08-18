Liquid is a Docker-based open-source authentication server that supercharges your product development by offering out of the box APIs for features like follow-unfollow, blocking, and banning so that you can focus on just your application logic. 🚀

![](https://github.com/shrihari-prakash/liquid/raw/main/images/liquid-banner.png)

Think of Liquid like integrating a preexisting authentication and user management server with your own codebase. You just boot up Liquid in a docker container with a few configuration files and it is all good to go.

## Before you start

There are a few dependencies for Liquid to run smoothly.

First of all, you need a MongoDB and Redis instance running. Redis is not absolutely required, but it is highly recommended that you have it. You can disable Redis by disabling the option `privilege.can-use-cache`. 

Secondly, you need a SendGrid account, because this is how Liquid sends emails to verify user accounts and reset account passwords. If you do not have a SendGrid account rightaway, you can disable SendGrid usage by disabling the following options: `user.account-creation.require-email-verification` (backend & frontend), `privilege.can-reset-password` (frontend). As you might notice, this will bypass email verifications when users are signing up and will also disable the forgot password button. Disabling these can be useful for development purposes.

## Installation

These are instructions to get Liquid up and running for the first time, after that, it is preferrable to edit configurations by your own and restart it.

1. Pull the docker image by using command `docker pull shrihariprakash/liquid`.
2. Create a collection in your database named `clients` and insert the following document into the collection (Make sure you edit the frontend URIs and secret in the document below):

```json
{
  "id": "application_client",
  "grants": [
    "client_credentials",
    "authorization_code",
    "refresh_token"
  ],
  "redirectUris": ["{{frontend-redirect-uri-1}}", "{{frontend-redirect-uri-2}}"],
  "secret": "super-secure-client-secret",
  "role": "internal_client",
  "scope": ["*"],
  "displayName": "Application Client"
}
```

3. Go to [Liquid Option Manager (Frontend)](https://liquid-om.netlify.app/frontend) and edit your frontend configurations. Edit properties `oauth.client-id` and `oauth.redirect-uri` to values from the document you just inserted into clients collection and export it. Feel free to explore other options related to UI customizations.
4. Now go to [Liquid Option Manager (Backend)](https://liquid-om.netlify.app/backend) and edit your backend configurations. For the most minimal setup, you will need to set:
   * `system.static.app-config-absolute-path` to `/environment/app-config.json`
   * `mongo-db.connection-string`
   * `sendgrid.api-key`
   * `sendgrid.outbound-email-address`
   * and options starting with `redis`. 
5. Export the configuration and **save the file as `.env`** (preferrably put it on the same folder as your app-config.json).
6. Now open terminal in the folder that contains your app-config.json.
7. If you are on Windows, run `docker run -p 2000:2000 -v "%cd%":/environment --env-file .env --name liquid -itd shrihariprakash/liquid:latest`.
8. If you are on Linux, run `docker run -p 2000:2000 -v "$(pwd)":/environment --env-file .env --name liquid -itd shrihariprakash/liquid:latest`.
9. All done ✨, navigating to `host-machine:2000` should render login page. All the APIs are ready to be called from your other services. If the rest of your project is running on Node, you can use the [Liquid Node Connector](https://www.npmjs.com/package/liquid-node-connector) to authenticate users connecting to your service and also to get client tokens to interact with Liquid client APIs. [Click here for Swagger](https://shrihari-prakash.github.io/liquid-docs). Also see Sign Up and Login section in the bottom of this document to find how to handle redirects from your app for authentication.

### API Documentation

In development environment, swagger is available at http://localhost:2000/docs. This has the documentation for all the additional functionalities that the service offers apart from OAuth. For OAuth itself, any regular OAuth documentation should work with this. OAuth related functionalities are available at `/oauth`.

### Sign Up

1. To create an account, visit `/signup` and fill the details.
2. Click on Create Account.
3. If you are running this on dev mode, a code is printed in your console. Enter this code on the verification page.

### Login

1. To authenticate, redirect to `/login?redirect={{your_target_uri}}&theme={{light | dark}}` and enter your credentials. Note that the value of redirect parameter must be one of the values configured in `redirectUris` of Setup(2).
2. If the credentials are correct, the application redirects the control to the url specified in `redirect` parameter with the state and authorization code.
3. In your application logic, you can use this code in exchange for an access and refresh token using the `authorization_code` grant.

## Editing Liquid configurations

Although there is a web app to edit your Liquid configurations, when you want to have fine grain control over your options, manually editing the configuration is your best bet. 

### Backend

All the available configurations are listed in this file: https://github.com/shrihari-prakash/liquid/blob/main/src/service/configuration/options.json
When you want to set an option, you just copy the `envName` field of an option and add it to your .env file (mentioned in step 4 of installation).

Here's a sample `.env` file:

```env
MONGO_DB_CONNECTION_STRING=mongodb://localhost:27017/liquid
SYSTEM_APP_NAME=My App
SYSTEM_STATIC_APP_CONFIG_ABSOLUTE_PATH=/environment/app-config.json
```

### Frontend

All the available configurations are listed in this file: https://github.com/shrihari-prakash/liquid/blob/main/src/public/configuration/options.json
When you want to set an option, you would copy the `name` field of the option and set it in app-config.json (step 3 of installation).

Here's a sample `app-config.json` file:
```json
{
  "oauth.client-id": "application_client",
  "oauth.redirect-uri": "http://localhost:2000/health",
  "content.app-name": "My App",
  "content.app-tagline": "My App Tagline."
}
```
