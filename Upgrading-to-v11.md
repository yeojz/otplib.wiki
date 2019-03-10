### Table of Contents

-   [API Changes](#api-changes)

---

### API Changes
 
As suggested in [#126](https://github.com/yeojz/otplib/issues/126), the `keyuri` utility now
uri-encodes the `user` and `service` parameters.  

Previously in v10.x.x and below:

```js
// v10.x.x and below
const otpauth = otplib.authenticator.keyuri(
    encodeURIComponent(user), encodeURIComponent(service), secret);
```

In v11.x.x

```js 
// v11.x.x and above
const otpauth = otplib.authenticator.keyuri(user, service, secret);
```