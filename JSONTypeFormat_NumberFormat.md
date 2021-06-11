# JSONTypeFormat.NumberFormat

The allowed "format" properties for `.number` schemas.

``` swift
public enum NumberFormat: RawRepresentable, Equatable, OpenAPIFormat 
```

## Inheritance

`Equatable`, [`OpenAPIFormat`](./OpenAPIFormat), `RawRepresentable`

## Nested Type Aliases

### `SwiftType`

``` swift
public typealias SwiftType = Double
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

### `float`

``` swift
case float
```

### `double`

``` swift
case double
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
public static var unspecified: NumberFormat 
```

### `jsonType`

``` swift
public var jsonType: JSONType 
```
