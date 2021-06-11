# JSONTypeFormat.IntegerFormat

The allowed "format" properties for `.integer` schemas.

``` swift
public enum IntegerFormat: RawRepresentable, Equatable, OpenAPIFormat 
```

## Inheritance

`Equatable`, [`OpenAPIFormat`](./OpenAPIFormat), `RawRepresentable`

## Nested Type Aliases

### `SwiftType`

``` swift
public typealias SwiftType = Int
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

### `int32`

``` swift
case int32
```

### `int64`

``` swift
case int64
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
public static var unspecified: IntegerFormat 
```

### `jsonType`

``` swift
public var jsonType: JSONType 
```

## Methods

### `extended(_:)`

``` swift
public static func extended(_ format: Extended) -> Self 
```
