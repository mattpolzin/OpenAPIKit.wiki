# OpenAPI.Discriminator

OpenAPI Spec "Disciminator Object"

``` swift
public struct Discriminator: Equatable 
```

See [OpenAPI Discriminator Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#discriminator-object).

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(propertyName:mapping:)`

``` swift
public init(propertyName: String,
                    mapping: [String: String]? = nil) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `propertyName`

``` swift
public let propertyName: String
```

### `mapping`

``` swift
public let mapping: [String: String]?
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
