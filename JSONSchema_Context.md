# JSONSchema.Context

The context that applies to all schemas.

``` swift
public struct Context<Format: OpenAPIFormat>: JSONSchemaContext, Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`, [`JSONSchemaContext`](./JSONSchemaContext)

## Initializers

### `init(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:example:)`

``` swift
public init(format: Format = .unspecified, required: Bool = true, nullable: Bool = false, permissions: Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil)
```

### `init(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:example:)`

``` swift
public init(format: Format = .unspecified, required: Bool = true, nullable: Bool = false, permissions: Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, example: String)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `format`

``` swift
let format: Format
```

### `required`

``` swift
let required: Bool
```

### `nullable`

``` swift
let nullable: Bool
```

### `permissions`

``` swift
let permissions: Permissions
```

### `deprecated`

``` swift
let deprecated: Bool
```

### `title`

``` swift
let title: String?
```

### `description`

``` swift
let description: String?
```

### `externalDocs`

``` swift
let externalDocs: OpenAPI.ExternalDocumentation?
```

### `discriminator`

An object used to discriminate upon the options for a child object's
schema in a polymorphic context.

``` swift
let discriminator: OpenAPI.Discriminator?
```

Discriminators are only applicable when used in conjunction with
`allOf`, `anyOf`, or `oneOf`.

Still, they need to be supported on the
`JSONSchema.Context` (which is not used with those three special
schema types) because the specification states that a discriminator can
be placed on a parent object (one level up from an `allOf`, `anyOf`,
or `oneOf`) as a way to reduce redundancy.

See [OpenAPI Discriminator Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#discriminator-object).

### `allowedValues`

The OpenAPI spec calls this "enum"

``` swift
let allowedValues: [AnyCodable]?
```

If not specified, it is assumed that any
value of the given format is allowed.
NOTE: I would like the array of allowed
values to have the type `Format.SwiftType`
but this is not tractable because I also
want to be able to automatically turn any
Swift type that will get *encoded as
something compatible with* `Format.SwiftType`
into an allowed value.

### `example`

``` swift
let example: AnyCodable?
```

### `readOnly`

``` swift
var readOnly: Bool
```

### `writeOnly`

``` swift
var writeOnly: Bool
```

## Methods

### `optionalContext()`

Return the optional version of this Context

``` swift
public func optionalContext() -> JSONSchema.Context<Format>
```

### `requiredContext()`

Return the required version of this context

``` swift
public func requiredContext() -> JSONSchema.Context<Format>
```

### `nullableContext()`

Return the nullable version of this context

``` swift
public func nullableContext() -> JSONSchema.Context<Format>
```

### `with(allowedValues:)`

Return this context with the given list of possible values

``` swift
public func with(allowedValues: [AnyCodable]) -> JSONSchema.Context<Format>
```

### `with(example:)`

Return this context with the given example

``` swift
public func with(example: AnyCodable) -> JSONSchema.Context<Format>
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
