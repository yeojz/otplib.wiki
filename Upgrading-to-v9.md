### Table of Contents

-   [Behaviour Changes](#behaviour-changes)
    -   [Look-forward validations](#look-forward-validations)

---

### Behaviour Changes

#### Look-forward validations

`options.window` now checks **past AND future** windows if an integer is set. 
To only check past OR future windows only, you define an integer array in the style of `[past, future]`