# JSONReference.Path

A JSON Reference path.

``` swift
public struct Path: ExpressibleByArrayLiteral, ExpressibleByStringLiteral, LosslessStringConvertible, RawRepresentable, Equatable, Hashable 
```

As described by the [JSON pointer specification](https://tools.ietf.org/html/draft-ietf-appsawg-json-pointer-04)
and following the URI specification for a "fragment" found in
[RFC 3986](https://tools.ietf.org/html/rfc3986).

This path does *not* start with "\#". It starts with a forward slash. By contrast, an
`InternalReference` starts with "\#" and is followed by the start of a `Path`.

## Inheritance

`Equatable`, `ExpressibleByArrayLiteral`, `ExpressibleByStringLiteral`, `Hashable`, `LosslessStringConvertible`, `RawRepresentable`

## Initializers

### `init(arrayLiteral:)`

``` swift
public init(arrayLiteral elements: PathComponent...) 
```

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

## Properties

### `components`

The Path's components. In the `rawValue`, these components are joined
with forward slashes '/' per the JSON Reference specification.

``` swift
public var components: [PathComponent]
```

### `description`

``` swift
public var description: String 
```

### `rawValue`

``` swift
public var rawValue: String 
```
