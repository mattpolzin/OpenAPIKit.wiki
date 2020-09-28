# JSONSchema.ArrayContext

The context that only applies to `.array` schemas.

``` swift
public struct ArrayContext: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(items:maxItems:minItems:uniqueItems:)`

``` swift
public init(items: JSONSchema? = nil, maxItems: Int? = nil, minItems: Int? = nil, uniqueItems: Bool? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `items`

A JSON Type Node that describes
the type of each element in the array.

``` swift
let items: JSONSchema?
```

### `maxItems`

Maximum number of items in array.

``` swift
let maxItems: Int?
```

### `_minItems`

``` swift
let _minItems: Int?
```

### `minItems`

Minimum number of items in array.
Defaults to 0.

``` swift
var minItems: Int
```

### `_uniqueItems`

``` swift
let _uniqueItems: Bool?
```

### `uniqueItems`

Setting to true indicates all
elements of the array are expected
to be unique. Defaults to false.

``` swift
var uniqueItems: Bool
```

## Methods

### `combined(with:)`

``` swift
internal func combined(with other: JSONSchema.ArrayContext) throws -> JSONSchema.ArrayContext
```

### `validatedContext()`

``` swift
internal func validatedContext() throws -> JSONSchema.ArrayContext
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
