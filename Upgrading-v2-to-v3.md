Upgrading v2 to v3
--

#### Method Map:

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


#### Requires
If you want specific functionality, you may do 
```javascript
var totp = require('otplib/lib/totp')
``` 
instead of 
```javascript
var otplib = require('otplib');
var totp = otplib.totp;
```

#### Compatibility Library

In order to ease migration, you may use the v2 API compatible library.
```javascript
var otplib = require('otplib/v2');
```

