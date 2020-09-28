# JSONSchema.ObjectContext

The context that only applies to `.object` schemas.

``` swift
public struct ObjectContext: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(properties:additionalProperties:maxProperties:minProperties:)`

``` swift
public init(properties: [String: JSONSchema], additionalProperties: Either<Bool, JSONSchema>? = nil, maxProperties: Int? = nil, minProperties: Int? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `maxProperties`

The maximum number of properties the object
is allowed to have.

``` swift
let maxProperties: Int?
```

### `_minProperties`

``` swift
let _minProperties: Int?
```

### `properties`

``` swift
let properties: [String: JSONSchema]
```

### `additionalProperties`

Either a boolean or a schema defining or allowing
additional properties on this object.

``` swift
let additionalProperties: Either<Bool, JSONSchema>?
```

A value of `false` means that only properties listed
in the `properties` dictionary may be defined on
this object.

A value of `true` means that properties
not named in the `properties` dictionary are
allowed.

A `JSONSchema` value means that additional
properties not listed in the `properties` dictionary
are allowed but must match the given schema.

A `nil` value is treated like a `true` value but
allows you to omit the property from encoding.

### `requiredProperties`

The properties of this object that are required.

``` swift
var requiredProperties: [String]
```

> Note: An object's required properties array is determined by looking at its properties' required Bool.

### `optionalProperties`

The properties of this object that are optional.

``` swift
var optionalProperties: [String]
```

> Note: An object's optional properties array is determined by looking at its properties' required Bool.

### `minProperties`

The minimum number of properties allowed.

``` swift
var minProperties: Int
```

This might constradict a value explicitly specified on initialization
or when decoding if the number of required properties is greater
than the explicitly set minimum.

## Methods

### `combined(with:resolvingIn:)`

``` swift
internal func combined(with other: JSONSchema.ObjectContext, resolvingIn components: OpenAPI.Components) throws -> JSONSchema.ObjectContext
```

### `validatedContext()`

``` swift
internal func validatedContext() throws -> JSONSchema.ObjectContext
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `properties(_:takingRequirementsFrom:)`

Make any property not in the given "required" array optional.

``` swift
internal static func properties(_ properties: [String: JSONSchema], takingRequirementsFrom required: [String]) -> [String: JSONSchema]
```

All schemas are assumed required until a parent object schema
omits the property containing the schema from its required array.

This allows OpenAPIKit to store the concept of "requried" on each
schema instead of on the parenting object and to consider root
schemas (those not living in another object's properties dictionary)
to be required.

#### Parameters

  - properties: - properties: The properties before resolving optionality.
  - required: - required: The array of names of properties that should be required.
