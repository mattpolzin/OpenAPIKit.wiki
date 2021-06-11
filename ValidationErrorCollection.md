# ValidationErrorCollection

Collects `ValidationErrors`.

``` swift
public struct ValidationErrorCollection: Swift.Error, CustomStringConvertible 
```

This type is responsible for making it possible to collect validation
errors and throw one value (this collection) at the end of validation.

## Inheritance

`CustomStringConvertible`, `Swift.Error`

## Properties

### `values`

``` swift
public let values: [ValidationError]
```

### `description`

``` swift
public var description: String 
```
