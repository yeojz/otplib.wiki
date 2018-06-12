### Table of Contents

-   [Deprecations](#deprecations)

---

### Deprecations

Under the index import, i.e. `import otplib from 'otplib'`, the classes for `Authenticator`, `TOTP`, `HOTP` are no longer exported. Only their instances are imported. This is to minimise confusion as well as simplify the TypeScript definitions.

The classes are still available via the class prototype. e.g. `otplib.hotp.HOTP`