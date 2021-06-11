# InconsistencyError

This error type is thrown when a problem *during* encoding or decoding but the
problem is not inherent to the types or structures but rather specific
to the OpenAPI specification rules.

``` swift
public struct InconsistencyError: Swift.Error, CustomStringConvertible, OpenAPIError 
```

## Inheritance

`CustomStringConvertible`, [`OpenAPIError`](./OpenAPIError), `Swift.Error`

## Properties

### `subjectName`

``` swift
public let subjectName: String
```

### `details`

``` swift
public let details: String
```

### `codingPath`

``` swift
public let codingPath: [CodingKey]
```

### `contextString`

``` swift
public var contextString: String 
```

### `errorCategory`

``` swift
public var errorCategory: ErrorCategory 
```

### `localizedDescription`

``` swift
public var localizedDescription: String 
```

### `description`

``` swift
public var description: String 
```
