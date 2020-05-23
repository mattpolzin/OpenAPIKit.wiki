# AnyCodable

A type-erased `Codable` value.

``` swift
public struct AnyCodable
```

The `AnyCodable` type forwards encoding and decoding responsibilities
to an underlying value, hiding its specific underlying type.

You can encode or decode mixed-type values in dictionaries
and other collections that require `Encodable` or `Decodable` conformance
by declaring their contained type to be `AnyCodable`.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(_:)`

``` swift
public init<T>(_ value: T?)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

### `init(nilLiteral:)`

``` swift
public init(nilLiteral _: ())
```

### `init(booleanLiteral:)`

``` swift
public init(booleanLiteral value: Bool)
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int)
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double)
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String)
```

### `init(arrayLiteral:)`

``` swift
public init(arrayLiteral elements: Any)
```

### `init(dictionaryLiteral:)`

``` swift
public init(dictionaryLiteral elements: (AnyHashable, Any))
```

## Properties

### `value`

``` swift
let value: Any
```

### `description`

``` swift
var description: String
```

### `debugDescription`

``` swift
var debugDescription: String
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `encode(nsnumber:into:)`

<dl>
<dt><code>os(macOS) || os(iOS) || os(watchOS) || os(tvOS)</code></dt>
<dd>

``` swift
private func encode(nsnumber: NSNumber, into container: inout SingleValueEncodingContainer) throws
```

</dd>
</dl>

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: AnyCodable, rhs: AnyCodable) -> Bool
```
