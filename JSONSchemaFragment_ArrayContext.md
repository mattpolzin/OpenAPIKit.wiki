# JSONSchemaFragment.ArrayContext

``` swift
public struct ArrayContext: Equatable
```

## Inheritance

`Decodable`, `Equatable`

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

``` swift
var items: JSONSchema?
```

### `maxItems`

``` swift
var maxItems: Int?
```

### `minItems`

``` swift
var minItems: Int?
```

### `uniqueItems`

``` swift
var uniqueItems: Bool?
```
