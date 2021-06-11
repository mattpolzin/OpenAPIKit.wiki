# OpenAPI.RuntimeExpression

OpenAPI Spec "Runtime Expression"

``` swift
public enum RuntimeExpression: RawRepresentable, Equatable 
```

See \[OpenAPI Runtime Expression\[(https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md\#runtime-expressions).

## Inheritance

`Equatable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: String) 
```

## Enumeration Cases

### `url`

``` swift
case url
```

### `method`

``` swift
case method
```

### `statusCode`

``` swift
case statusCode
```

### `request`

``` swift
case request(Source)
```

### `response`

``` swift
case response(Source)
```

## Properties

### `rawValue`

``` swift
public var rawValue: String 
```
