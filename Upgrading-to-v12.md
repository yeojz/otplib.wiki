> v12.x is a huge rewrite in terms of architecture and language.

## 1-1 Migration

In order to ease migration, a module preset is provided for users coming from v11.x.

```js
// instead of 
import { authenticator, hotp, totp } from 'otplib';

// update to
import { authenticator, hotp, totp } from 'otplib/preset-v11';
// you might need to do a `npm install thirty-two`
```

## Imports

The entry point of the module has changed. The default initialised classes are no longer found within core.

```js
// Update the following
import otplib from 'otplib';
import * as otplib from 'otplib';

// to one of the following
import * as otplib from 'otplib/preset-default';
import { authenticator, hotp, totp } from 'otplib/preset-default';

// or any one of the presets listed in README.md
```

## Dependencies

As the package moved towards a more pluggable interface, they are now listed under devDependencies. As such, you would need to install the corresponding `npm` modules for the plugins. These are listed in the README.md.

For example:

```bash
# Past
npm install otplib

# Now
npm install otplib thirty-two
```


# WORK-IN-PROGRESS

