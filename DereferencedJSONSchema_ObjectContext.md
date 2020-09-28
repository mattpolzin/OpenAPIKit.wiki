# DereferencedJSONSchema.ObjectContext

The context that only applies to `.object` schemas.

``` swift
public struct ObjectContext: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init?(_:)`

``` swift
public init?(_ objectContext: JSONSchema.ObjectContext)
```

### `init(_:resolvingIn:)`

``` swift
internal init(_ objectContext: JSONSchema.ObjectContext, resolvingIn components: OpenAPI.Components) throws
```

### `init(properties:additionalProperties:maxProperties:minProperties:)`

``` swift
internal init(properties: [String: DereferencedJSONSchema], additionalProperties: Either<Bool, DereferencedJSONSchema>? = nil, maxProperties: Int? = nil, minProperties: Int? = nil)
```

## Properties

### `maxProperties`

``` swift
let maxProperties: Int?
```

### `_minProperties`

``` swift
let _minProperties: Int?
```

### `properties`

``` swift
let properties: [String: DereferencedJSONSchema]
```

### `additionalProperties`

``` swift
let additionalProperties: Either<Bool, DereferencedJSONSchema>?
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

### `jsonSchemaObjectContext`

``` swift
var jsonSchemaObjectContext: JSONSchema.ObjectContext
```
