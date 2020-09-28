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
public init(maxLength: Int? = nil, minLength: Int? = nil, pattern: String? = nil)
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

### `_minLength`

``` swift
let _minLength: Int?
```

### `minLength`

``` swift
var minLength: Int
```

### `pattern`

Regular expression

``` swift
let pattern: String?
```

## Methods

### `combined(with:)`

``` swift
internal func combined(with other: JSONSchema.StringContext) throws -> JSONSchema.StringContext
```

### `validatedContext()`

``` swift
internal func validatedContext() throws -> JSONSchema.StringContext
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
