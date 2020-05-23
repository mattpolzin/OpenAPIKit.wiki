# JSONSchemaFragment.ObjectContext

``` swift
public struct ObjectContext: Equatable
```

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(maxProperties:minProperties:properties:additionalProperties:required:)`

``` swift
public init(maxProperties: Int? = nil, minProperties: Int? = nil, properties: [String: JSONSchema]? = nil, additionalProperties: Either<Bool, JSONSchema>? = nil, required: [String]? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `maxProperties`

``` swift
var maxProperties: Int?
```

### `minProperties`

``` swift
var minProperties: Int?
```

### `properties`

``` swift
var properties: [String: JSONSchema]?
```

### `additionalProperties`

``` swift
var additionalProperties: Either<Bool, JSONSchema>?
```

### `required`

``` swift
var required: [String]?
```
