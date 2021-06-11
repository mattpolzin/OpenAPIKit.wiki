# OpenAPI.Error

An `OpenAPI.Error` can be constructed from any error thrown while decoding
an OpenAPI document.  This wrapper provides a superior human-readable error
and a human readable coding path.

``` swift
public struct Error: Swift.Error, CustomStringConvertible 
```

Example:

``` 
do {
    document = try JSONDecoder().decode(OpenAPI.Document.self, from: ...)
} catch let error {
    let prettyError = OpenAPI.Error(from: error)
    print(prettyError.localizedDescription)
    print(prettyError.codingPathString)
}
```

## Inheritance

`CustomStringConvertible`, `Swift.Error`

## Initializers

### `init(from:)`

``` swift
public init(from underlyingError: Swift.Error) 
```

## Properties

### `localizedDescription`

``` swift
public let localizedDescription: String
```

### `codingPath`

``` swift
public let codingPath: [CodingKey]
```

### `underlyingError`

``` swift
public let underlyingError: Swift.Error
```

### `codingPathString`

``` swift
public var codingPathString: String 
```

### `description`

``` swift
public var description: String 
```
