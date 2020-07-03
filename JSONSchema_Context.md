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

``` swift
let discriminator: OpenAPI.Discriminator?
```

### `allowedValues`

``` swift
let allowedValues: [AnyCodable]?
```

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
