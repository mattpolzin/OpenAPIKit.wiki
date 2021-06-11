# JSONSchema.NumericContext

The context that only applies to `.number` schemas.

``` swift
public struct NumericContext: Equatable 
```

> 

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(multipleOf:maximum:minimum:)`

``` swift
public init(
            multipleOf: Double? = nil,
            maximum: (Double, exclusive: Bool)? = nil,
            minimum: (Double, exclusive: Bool)? = nil
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `multipleOf`

A numeric instance is valid only if division by this keyword's value results in an integer. Defaults to nil.

``` swift
public let multipleOf: Double?
```

### `maximum`

``` swift
public let maximum: Bound?
```

### `minimum`

``` swift
public let minimum: Bound?
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
