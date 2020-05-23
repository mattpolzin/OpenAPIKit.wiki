# JSONSchema.ObjectContext

The context that only applies to `.object` schemas.

``` swift
public struct ObjectContext: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(properties:additionalProperties:maxProperties:minProperties:)`

``` swift
public init(properties: [String: JSONSchema], additionalProperties: Either<Bool, JSONSchema>? = nil, maxProperties: Int? = nil, minProperties: Int = 0)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `maxProperties`

``` swift
let maxProperties: Int?
```

### `_minProperties`

``` swift
let _minProperties: Int
```

### `properties`

``` swift
let properties: [String: JSONSchema]
```

### `additionalProperties`

``` swift
let additionalProperties: Either<Bool, JSONSchema>?
```

### `requiredProperties`

``` swift
var requiredProperties: [String]
```

### `optionalProperties`

``` swift
var optionalProperties: [String]
```

### `minProperties`

The minimum number of properties allowed.

``` swift
var minProperties: Int
```

This might constradict a value explicitly specified on initialization
or when decoding if the number of required properties is greater
than the explicitly set minimum.

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
