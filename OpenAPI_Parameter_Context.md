# OpenAPI.Parameter.Context

OpenAPI Spec "Parameter Object" location-specific configuration.

``` swift
public enum Context
```

See [OpenAPI Parameter Locations](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#parameter-locations).

Query, Header, and Cookie parameters are
all optional by default unless you pass
`required: true` to the context construction.
Path parameters are always required.

## Inheritance

`Equatable`

## Enumeration Cases

### `query`

``` swift
case query(required: Bool, allowEmptyValue: Bool)
```

### `header`

``` swift
case header(required: Bool)
```

### `path`

``` swift
case path
```

### `cookie`

``` swift
case cookie(required: Bool)
```

## Properties

### `query`

An optional query parameter that does not allow
empty values.

``` swift
var query: Context
```

### `header`

An optional header parameter.

``` swift
var header: Context
```

### `cookie`

An optional cookie parameter.

``` swift
var cookie: Context
```

### `inQuery`

``` swift
var inQuery: Bool
```

### `inHeader`

``` swift
var inHeader: Bool
```

### `inPath`

``` swift
var inPath: Bool
```

### `inCookie`

``` swift
var inCookie: Bool
```

### `required`

``` swift
var required: Bool
```

## Methods

### `query(required:)`

``` swift
public static func query(required: Bool) -> Context
```

### `query(allowEmptyValue:)`

``` swift
public static func query(allowEmptyValue: Bool) -> Context
```
