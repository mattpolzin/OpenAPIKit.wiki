# OpenAPI.ComponentKey

``` swift
public struct ComponentKey: RawRepresentable, ExpressibleByStringLiteral, Codable, Equatable, Hashable, StringConvertibleHintProvider
```

## Inheritance

`Codable`, `Equatable`, `ExpressibleByStringLiteral`, `Hashable`, `RawRepresentable`, [`StringConvertibleHintProvider`](./StringConvertibleHintProvider)

## Initializers

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: StringLiteralType)
```

### `init?(rawValue:)`

``` swift
public init?(rawValue: String)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `rawValue`

``` swift
let rawValue: String
```

## Methods

### `problem(with:)`

``` swift
public static func problem(with proposedString: String) -> String?
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
