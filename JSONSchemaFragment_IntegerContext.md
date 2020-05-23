# JSONSchemaFragment.IntegerContext

``` swift
public struct IntegerContext: Equatable
```

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(multipleOf:maximum:exclusiveMaximum:minimum:exclusiveMinimum:)`

``` swift
public init(multipleOf: Int? = nil, maximum: Int? = nil, exclusiveMaximum: Bool? = nil, minimum: Int? = nil, exclusiveMinimum: Bool? = nil)
```

### `init?(from:)`

``` swift
public init?(from numericContext: NumericContext)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `multipleOf`

``` swift
var multipleOf: Int?
```

### `maximum`

``` swift
var maximum: Int?
```

### `exclusiveMaximum`

``` swift
var exclusiveMaximum: Bool?
```

### `minimum`

``` swift
var minimum: Int?
```

### `exclusiveMinimum`

``` swift
var exclusiveMinimum: Bool?
```
