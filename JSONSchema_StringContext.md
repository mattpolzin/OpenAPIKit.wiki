# JSONSchema.StringContext

The context that only applies to `.string` schemas.

``` swift
public struct StringContext: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(maxLength:minLength:pattern:)`

``` swift
public init(maxLength: Int? = nil, minLength: Int = 0, pattern: String? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `maxLength`

``` swift
let maxLength: Int?
```

### `minLength`

``` swift
let minLength: Int
```

### `pattern`

Regular expression

``` swift
let pattern: String?
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
