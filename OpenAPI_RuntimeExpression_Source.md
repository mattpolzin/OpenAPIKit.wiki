# OpenAPI.RuntimeExpression.Source

``` swift
public enum Source: RawRepresentable, Equatable 
```

## Inheritance

`Equatable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: String) 
```

## Enumeration Cases

### `header`

A reference to one of the header parameters.

``` swift
case header(name: String)
```

### `query`

A reference to one of the query parameters.

``` swift
case query(name: String)
```

### `path`

A reference to one of the path parameters.

``` swift
case path(name: String)
```

### `body`

A JSON Pointer to part of the requset or response body.

``` swift
case body(JSONReference<JSONSchema>.InternalReference?)
```

You can leave the reference as `nil` to just refer to the body
as a whole.

## Properties

### `rawValue`

``` swift
public var rawValue: String 
```
