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

### `minItems`

Minimum number of items in array.
Defaults to 0.

``` swift
var minItems: Int
```

### `uniqueItems`

Setting to true indicates all
elements of the array are expected
to be unique. Defaults to false.

``` swift
var uniqueItems: Bool
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
