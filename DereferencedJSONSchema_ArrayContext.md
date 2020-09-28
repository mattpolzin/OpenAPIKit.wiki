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

### `init(_:resolvingIn:)`

``` swift
internal init(_ arrayContext: JSONSchema.ArrayContext, resolvingIn components: OpenAPI.Components) throws
```

### `init(items:maxItems:minItems:uniqueItems:)`

``` swift
internal init(items: DereferencedJSONSchema? = nil, maxItems: Int? = nil, minItems: Int? = nil, uniqueItems: Bool? = nil)
```

## Properties

### `items`

A JSON Type Node that describes
the type of each element in the array.

``` swift
let items: DereferencedJSONSchema?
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

### `jsonSchemaArrayContext`

``` swift
var jsonSchemaArrayContext: JSONSchema.ArrayContext
```
