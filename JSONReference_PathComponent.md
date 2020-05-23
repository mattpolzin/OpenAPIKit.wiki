# JSONReference.PathComponent

A JSON Reference path component, as described by the [JSON pointer specification](https://tools.ietf.org/html/draft-ietf-appsawg-json-pointer-04).

``` swift
public struct PathComponent: CodingKey, LosslessStringConvertible, RawRepresentable, ExpressibleByStringLiteral, Equatable, Hashable
```

> Important: The special characters \`'~'\` and \`'/'\` are handled as \`"~0"\` and \`"~1"\`, respectively.

## Inheritance

`CodingKey`, `Equatable`, `ExpressibleByStringLiteral`, `Hashable`, `LosslessStringConvertible`, `RawRepresentable`

## Initializers

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String)
```

### `init(_:)`

``` swift
public init(_ description: String)
```

### `init(rawValue:)`

``` swift
public init(rawValue: String)
```

### `init(stringValue:)`

``` swift
public init(stringValue: String)
```

### `init(intValue:)`

Creates a PathComponent that represents the
index in a JSON Array.

``` swift
public init(intValue: Int)
```

## Properties

### `decodedStringValue`

``` swift
let decodedStringValue: String
```

### `rawValue`

``` swift
var rawValue: String
```

### `stringValue`

The string value produces the human-readable path component but
not the proper string encoding of the path component per the
specification. Use the `rawValue` for a proper spec encoding.

``` swift
var stringValue: String
```

### `description`

The description produces the human-readable path component but
not the proper string encoding of the path component per the
specification. Use the `rawValue` for a proper spec encoding.

``` swift
var description: String
```

### `intValue`

``` swift
var intValue: Int?
```

## Methods

### `property(named:)`

``` swift
public static func property(named name: String) -> Self
```

### `index(_:)`

``` swift
public static func index(_ index: Int) -> Self
```
