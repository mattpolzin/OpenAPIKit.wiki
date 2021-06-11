# DereferencedJSONSchema.ArrayContext

The context that only applies to `.array` schemas.

``` swift
public struct ArrayContext: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init?(_:)`

``` swift
public init?(_ arrayContext: JSONSchema.ArrayContext) 
```

## Properties

### `items`

A JSON Type Node that describes
the type of each element in the array.

``` swift
public let items: DereferencedJSONSchema?
```

### `maxItems`

Maximum number of items in array.

``` swift
public let maxItems: Int?
```

### `minItems`

Minimum number of items in array.
Defaults to 0.

``` swift
public var minItems: Int 
```

### `uniqueItems`

Setting to true indicates all
elements of the array are expected
to be unique. Defaults to false.

``` swift
public var uniqueItems: Bool 
```
