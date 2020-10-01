# ValidationErrorCollection

Collects `ValidationErrors`.

``` swift
public struct ValidationErrorCollection: Swift.Error
```

This type is responsible for making it possible to collect validation
errors and throw one value (this collection) at the end of validation.

## Inheritance

`Swift.Error`

## Properties

### `values`

``` swift
let values: [ValidationError]
```
