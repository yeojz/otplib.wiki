### Table of Contents

-   [Deprecations](#deprecations)

---

### Deprecations

#### otplib/core default exports

When importing the root module, i.e. `import otplib from 'otplib'`, the classes for `Authenticator`, `TOTP`, `HOTP` are no longer exported. Only their instances are exported. 

```js
# original
export default {
  Authenticator,
  TOTP,
  HOTP,
  authenticator,
  totp,
  hotp
}

# new 
export default {
  authenticator,
  totp,
  hotp
}
```

This is to minimise confusion as well as simplify the TypeScript definitions.

The classes are still available via the class prototype. i.e.

```js
# before
const HOTP = otplib.HOTP
const TOTP = otplib.TOTP
const Authenticator = otplib.Authenticator

# after
const HOTP = otplib.hotp.HOTP
const TOTP = otplib.totp.TOTP
const Authenticator = otplib.authenticator.Authenticator
```