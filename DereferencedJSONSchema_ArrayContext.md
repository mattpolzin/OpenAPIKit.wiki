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

### `minItems`

Minimum number of items in array.
Defaults to 0.

``` swift
let minItems: Int
```

### `uniqueItems`

Setting to true indicates all
elements of the array are expected
to be unique. Defaults to false.

``` swift
let uniqueItems: Bool
```

### `jsonSchemaArrayContext`

``` swift
var jsonSchemaArrayContext: JSONSchema.ArrayContext
```
