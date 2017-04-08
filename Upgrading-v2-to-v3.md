## Table of Contents

- [Method change](#method-change)
- [Function specific requires](#function-specific-requires)
- [V2 compatibility layer](#v2-compatibility-layer)

## Method Changes

_Google Authenticator_

- `otplib.google.[METHOD]` -> `otplib.authenticator.[METHOD]`
- `otplib.google.secret()` -> `otplib.authenticator.generateSecret()`

_HOTP_

- `otplib.core.hotp()` -> `otplib.hotp.generate()`
- `otplib.core.checkHOTP()` -> `otplib.hotp.check()`

_TOTP_

- `otplib.core.totp()` -> `otplib.totp.generate()`
- `otplib.core.checkTOTP()` -> `otplib.totp.check()`

_Helpers_

- `otplib.core.helpers.[METHOD]` -> `otplib.[hotp|totp].utils.[METHOD]`

_Secret_

- `otplib.core.secret.generate()` -> `otplib.[hotp|totp].utils.generateSecret()`
- `otplib.core.secret.removeSpaces()` -> `otplib.[hotp|totp].utils.removeSpaces()`
- `otplib.core.secret.divideIntoSetsOf()` -> `otplib.[hotp|totp].utils.setsOf()`


## Function specific requires

If you want specific functionality, you may do 

```js
var totp = require('otplib/lib/totp')
``` 

instead of 

```js
var otplib = require('otplib');
var totp = otplib.totp;
```

## V2 compatibility layer

In order to ease migration, you may use the v2 API compatible library.

```js
var otplib = require('otplib/v2');
```

