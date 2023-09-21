## Important backend configurations to update

To make Liquid production ready, there are a few recommended configurations to be done on the backend side:

1. Update `cookie-session-secret` to a random string. You can use [this tool](https://www.uuidgenerator.net/guid) to generate one.
2. Set `cookie.secure` to true.
3. Set `environment` to production.
4. Set `system.reverse-proxy-mode` to true if you intend to use a reverse proxy like Nginx.
5. Set `environment` to production.
6. Set `user.account-creation.require-email-verification` to true.
7. Set `privilege.can-reset-password` to true.
8. Set `system.email-adapter` to `sendgrid`.
9. Set `sendgrid.api-key` to your SendGrid API key.
10. Set `sendgrid.outbound-email-address` to the email address that you intend to send emails to users from.
11. Set `privilege.can-use-cache` to true.
12. Set options `redis.port`, `redis.host`, `redis.username`, `redis.password`, and `redis.db`.
13. Configure the MongoDB URL by setting `mongo-db.connection-string`.

## Recommended configurations for MongoDB

In a production setup, we recommend turning on transactions by setting the option `mongo-db.use-transactions` to true. This makes sure API calls with multiple write operations don't result in inconsistent database states if some of them fail and some of them succeed.

## Recommended configurations for account creation

To reduce the amount of spam accounts, Liquid has an IP based user account creation throttling mechanism. You can turn this on by setting `user.account-creation.enable-ip-based-throttle` to true. The window size for the throttle can be controlled by setting the option `user.account-creation.ip-based-throttle.window-size` to the desired number of seconds. For example, if you set `user.account-creation.ip-based-throttle.window-size` to 3600, Liquid will allow only one account per hour to be created from the same IP.

## Special Configurations for Nginx Reverse Proxy

It is important that you configure the `headers X-Forwarded-Proto` and `X-Forwarded-For` as follows to ensure that the security features work properly:

```nginx
location / {
  # other reverse proxy configurations...
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Forwarded-For $remote_addr;
}
```
