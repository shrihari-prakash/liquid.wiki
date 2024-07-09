Liquid offers a large variety of fields and attributes that you can use for various purposes. These fields are typically categorized into 3 categories according to how sensitive they are. Below is a list of all fields along with their sensitivity levels:

### Low
1. firstName
2. middleName
3. lastName
4. gender
5. preferredLanguage
6. designation
7. bio
8. customLink
9. pronouns
10. organization
11. ssoEnabled
12. ssoProvider

## Medium
1. email
2. emailVerified
3. secondaryEmail
4. secondaryEmailVerified
5. phone
6. phoneVerified
7. secondaryPhone
8. secondaryPhoneVerified

## High
1. username
2. password
3. role
5. addressLine1<sup>*</sup>
6. addressLine2<sup>*</sup>
7. city<sup>*</sup>
8. country
9. pincode<sup>*</sup>

_* - Can be patched, but field validations not available yet._

There are a few more fields that are not directly mutable by patch APIs, but by other specialized APIs. These are readable by all delegated and admin APIs.

## Verifications
See verifications API usage [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Admin#verify-user). Verifications are exclusive to admin APIs.

1. verified
2. verifiedDate
3. verifiedBy

## Suspensions
See ban API usage [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Client#ban-user) (Client API) and [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Admin#ban-user) (Admin API)
1. isBanned
2. bannedDate
3. bannedBy

## Restricted Accounts
By default, Liquid does not use `isRestricted` flag for anything at all. But this is a useful feature if you want to shadow ban a user. For instance, based on this flag, you could decide to restrict how often people see a user's post. See restrict API usage [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Client#restrict-user) (Client API) and [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Admin#verify-user) (Admin API)
1. isRestricted
2. restrictedDate
3. restrictedBy

## Credits / Virtual Money
Credits are usually similar to virtual money that you can use for controlling paid features. You can also use this as a reward points system. See usage [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Client#update-user-credits) (Client API) and [here](https://github.com/shrihari-prakash/liquid/wiki/API-Documentation-%E2%80%90-Admin#update-user-credits) (Admin API)

1. credits

If all are not enough for your use case, you can extend the user object by using the [Custom Data](https://github.com/shrihari-prakash/liquid/wiki/Features#custom-user-data) mechanism.