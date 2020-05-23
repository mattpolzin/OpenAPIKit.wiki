# JSONSchemaFragment.NumericContext

``` swift
public struct NumericContext: Equatable
```

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(multipleOf:maximum:exclusiveMaximum:minimum:exclusiveMinimum:)`

``` swift
public init(multipleOf: Double? = nil, maximum: Double? = nil, exclusiveMaximum: Bool? = nil, minimum: Double? = nil, exclusiveMinimum: Bool? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `multipleOf`

``` swift
var multipleOf: Double?
```

### `maximum`

``` swift
var maximum: Double?
```

### `exclusiveMaximum`

``` swift
var exclusiveMaximum: Bool?
```

### `minimum`

``` swift
var minimum: Double?
```

### `exclusiveMinimum`

``` swift
var exclusiveMinimum: Bool?
```
