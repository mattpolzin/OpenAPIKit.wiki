# JSONTypeFormat.ObjectFormat

The allowed "format" properties for `.object` schemas.

``` swift
public enum ObjectFormat: RawRepresentable, Equatable, OpenAPIFormat 
```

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
public static var unspecified: ObjectFormat 
```

### `jsonType`

``` swift
public var jsonType: JSONType 
```
