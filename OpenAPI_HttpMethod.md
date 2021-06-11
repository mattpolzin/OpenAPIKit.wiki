# OpenAPI.HttpMethod

Represents the HTTP methods supported by the
OpenAPI Specification.

``` swift
public enum HttpMethod: String, CaseIterable 
```

See [OpenAPI Path Item Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#path-item-object) because the supported
HTTP methods are enumerated as properties on that
object.

## Inheritance

`CaseIterable`, `String`

## Enumeration Cases

### `get`

``` swift
case get = "GET"
```

### `post`

``` swift
case post = "POST"
```

### `patch`

``` swift
case patch = "PATCH"
```

### `put`

``` swift
case put = "PUT"
```

### `delete`

``` swift
case delete = "DELETE"
```

### `head`

``` swift
case head = "HEAD"
```

### `options`

``` swift
case options = "OPTIONS"
```

### `trace`

``` swift
case trace = "TRACE"
```
