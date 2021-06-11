# OpenAPI.Path

OpenAPI Spec "Paths Object" path field pattern support.

``` swift
public struct Path: RawRepresentable, Equatable, Hashable 
```

See [OpenAPI Paths Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#paths-object)
and [OpenAPI Patterned Fields](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#patterned-fields).

## Inheritance

`Decodable`, `Encodable`, `Equatable`, `ExpressibleByStringLiteral`, `Hashable`, `RawRepresentable`

## Initializers

### `init(_:)`

``` swift
public init(_ components: [String]) 
```

### `init(rawValue:)`

``` swift
public init(rawValue: String) 
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `components`

``` swift
public let components: [String]
```

### `rawValue`

``` swift
public var rawValue: String 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
