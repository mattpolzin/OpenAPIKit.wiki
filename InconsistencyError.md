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
let subjectName: String
```

### `details`

``` swift
let details: String
```

### `codingPath`

``` swift
let codingPath: [CodingKey]
```

### `contextString`

``` swift
var contextString: String
```

### `errorCategory`

``` swift
var errorCategory: ErrorCategory
```

### `localizedDescription`

``` swift
var localizedDescription: String
```

### `description`

``` swift
var description: String
```
