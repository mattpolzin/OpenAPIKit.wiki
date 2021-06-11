# ValidationError

Validation errors are just a textual reason for validation failure and
a coding path where the validation error occurred.

``` swift
public struct ValidationError: Swift.Error, CustomStringConvertible 
```

## Inheritance

`CustomStringConvertible`, `Swift.Error`

## Initializers

### `init(reason:at:)`

Create a new `ValidationError` with the given
reason and location (coding path).

``` swift
public init(reason: String, at path: [CodingKey]) 
```

## Properties

### `reason`

The reason for the validation failure.

``` swift
public let reason: String
```

### `codingPath`

The location where the failure occurred.

``` swift
public let codingPath: [CodingKey]
```

### `codingPathString`

A string representation of the whole coding
path.

``` swift
public var codingPathString: String 
```

### `description`

``` swift
public var description: String 
```
