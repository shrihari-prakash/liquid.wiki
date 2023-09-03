> This page is only for people who wish to contribute to Liquid or would like to run and debug Liquid on local machine. For everyone else, instructions to run Liquid is on the [Liquid Wiki Home](https://github.com/shrihari-prakash/liquid/wiki).

1. Run `npm i`.
2. Run the following command (without brackets):
```bash
node ./scripts/create-application-client mongodbConenctionString={{mongodb_connection_string}} clientSecret={{client_secret}} redirectUrls={{comma_seperated_list_of_redirect_urls}}
```
3. Copy and rename file `src/app-config.sample.json` to `app-config.json` and replace the variables (most importantly, `oauth.client-id` and `oauth.redirect-uri` from previous step).
4. A large part of the service is configurable. You can find the configurable options in file [src/service/configuration/options.json](https://github.com/shrihari-prakash/liquid/blob/main/src/service/configuration/options.json). Parameters like MongoDB connection string and Redis connection settings can be changed. Simply copy the envName of the option youd like to set and put it in your .env with your intended value. For the most minimal setup, you probably need to change only `MONGO_DB_CONNECTION_STRING`, `REDIS_PORT`, `REDIS_HOST`, `REDIS_USERNAME` and `REDIS_PASSWORD`. Then set `SYSTEM_STATIC_APP_CONFIG_ABSOLUTE_PATH` to the path of the file created in step 3 and set `NODE_ENV` to development. Alternatively, you could also use the [Liquid Option Manager](https://liquid-om.netlify.app/) to edit your service backend configurations and export them as `.env` to use in your setup.
1. Start the server using command `npm run start:dev` (Or better yet, press the debug button if you are on VS Code). Your service should be running on http://localhost:2000/.
1. Run `npm run build` to output production ready code.