# JSONSchemaResolutionError

``` swift
public struct JSONSchemaResolutionError: Swift.Error, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, `Swift.Error`

## Initializers

### `init(_:)`

``` swift
internal init(_ underlyingError: _JSONSchemaResolutionError)
```

## Properties

### `underlyingError`

``` swift
let underlyingError: _JSONSchemaResolutionError
```

### `description`

``` swift
var description: String
```

### `unsupported`

``` swift
let unsupported: JSONSchemaResolutionError
```

### `typeConflict`

``` swift
let typeConflict: JSONSchemaResolutionError
```

### `formatConflict`

``` swift
let formatConflict: JSONSchemaResolutionError
```

### `attributeConflict`

``` swift
let attributeConflict: JSONSchemaResolutionError
```

### `inconsistency`

``` swift
let inconsistency: JSONSchemaResolutionError
```
