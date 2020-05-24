# JSONTypeFormat.BooleanFormat

The allowed "format" properties for `.boolean` schemas.

``` swift
public enum BooleanFormat
```

## Inheritance

`Equatable`, [`OpenAPIFormat`](./OpenAPIFormat), `RawRepresentable`

## Nested Type Aliases

### `SwiftType`

``` swift
public typealias SwiftType = Bool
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
case other(: String)
```

## Properties

### `rawValue`

``` swift
var rawValue: String
```

### `unspecified`

``` swift
var unspecified: BooleanFormat
```

### `jsonType`

``` swift
var jsonType: JSONType
```
