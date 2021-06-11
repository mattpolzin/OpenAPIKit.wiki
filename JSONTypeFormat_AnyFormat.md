# JSONTypeFormat.AnyFormat

A format used when no type is known or any type is allowed.

``` swift
public enum AnyFormat: RawRepresentable, Equatable, OpenAPIFormat 
```

There are no built-in formats that do not have an associated
type, but it is still important to be able to specify a format without
a type. This can come into play when writing fragments of schemas
to be combined later.

## Inheritance

`Equatable`, [`OpenAPIFormat`](./OpenAPIFormat), `RawRepresentable`

## Nested Type Aliases

### `SwiftType`

``` swift
public typealias SwiftType = AnyCodable
```

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: String) 
```

## Enumeration Cases

### `generic`

``` swift
case generic
```

### `other`

``` swift
case other(String)
```

## Properties

### `rawValue`

``` swift
public var rawValue: String 
```

### `unspecified`

``` swift
public static var unspecified: AnyFormat 
```

### `jsonType`

``` swift
public var jsonType: JSONType 
```
