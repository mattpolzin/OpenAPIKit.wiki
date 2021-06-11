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

## Properties

### `maxProperties`

``` swift
public let maxProperties: Int?
```

### `properties`

``` swift
public let properties: [String: DereferencedJSONSchema]
```

### `additionalProperties`

``` swift
public let additionalProperties: Either<Bool, DereferencedJSONSchema>?
```

### `requiredProperties`

``` swift
public var requiredProperties: [String] 
```

### `optionalProperties`

``` swift
public var optionalProperties: [String] 
```

### `minProperties`

The minimum number of properties allowed.

``` swift
public var minProperties: Int 
```

This might constradict a value explicitly specified on initialization
or when decoding if the number of required properties is greater
than the explicitly set minimum.
