---

## Releases

For more information, check out the Github [Releases](https://github.com/yeojz/otplib/releases) page. 
This document only lists down future versions and Pre 1.1.0 release.

---
## Pipeline

### feature/4.0.0

__code__

-   abstracted out functions
-   maintain both class based and functional based contracts
-   introduced SHA-256 and SHA-512 support for TOTP
-   import path for dependents changed. instead of `otplib/lib/classes/...`, it's `otplib/classes/...`
-   ES6 and babel transpiled. Therefore `require('otplib`).default` is needed at the moment.

__tests__

-   checked against RFC 4226 sample vectors  
-   checked against RFC 6238 sample vectors
-   added coverage reporting
-   brought up coverage to > 90%

__devops__

-   switched to yarn
-   normalised deployment process my other packages 
-   moved over to Circle CI
-   added coveralls support

__chore__

-   updated package dependencies
-   updated docs

---

## Pre v1.1.0 Changelogs

### v1.0.0

-   (note) Stable Release

### v0.0.3

-   (note) bumped version to publish

### v0.0.2

-   (updated) API movement

### v0.0.1

-   (note) First Prototype
