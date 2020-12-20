# JSONSchema.CoreContext

The context that applies to all schemas.

``` swift
public struct CoreContext<Format: OpenAPIFormat>: JSONSchemaContext, Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`, [`JSONSchemaContext`](./JSONSchemaContext)

## Initializers

### `init(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:defaultValue:example:)`

``` swift
public init(format: Format = .unspecified, required: Bool = true, nullable: Bool? = nil, permissions: Permissions? = nil, deprecated: Bool? = nil, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, defaultValue: AnyCodable? = nil, example: AnyCodable? = nil)
```

### `init(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:defaultValue:example:)`

``` swift
public init(format: Format = .unspecified, required: Bool = true, nullable: Bool? = nil, permissions: Permissions? = nil, deprecated: Bool? = nil, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, defaultValue: AnyCodable? = nil, example: String)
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

### `defaultValue`

``` swift
let defaultValue: AnyCodable?
```

### `example`

``` swift
let example: AnyCodable?
```

### `nullable`

``` swift
var nullable: Bool
```

### `permissions`

``` swift
var permissions: Permissions
```

### `deprecated`

``` swift
var deprecated: Bool
```

### `formatString`

``` swift
var formatString: String?
```

### `readOnly`

``` swift
var readOnly: Bool
```

### `writeOnly`

``` swift
var writeOnly: Bool
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

## Methods

### `optionalContext()`

Return the optional version of this Context

``` swift
public func optionalContext() -> JSONSchema.CoreContext<Format>
```

### `requiredContext()`

Return the required version of this context

``` swift
public func requiredContext() -> JSONSchema.CoreContext<Format>
```

### `nullableContext()`

Return the nullable version of this context

``` swift
public func nullableContext() -> JSONSchema.CoreContext<Format>
```

### `with(allowedValues:)`

Return this context with the given list of possible values

``` swift
public func with(allowedValues: [AnyCodable]) -> JSONSchema.CoreContext<Format>
```

### `with(defaultValue:)`

Return this context with the given default value.

``` swift
public func with(defaultValue: AnyCodable) -> JSONSchema.CoreContext<Format>
```

### `with(example:)`

Return this context with the given example

``` swift
public func with(example: AnyCodable) -> JSONSchema.CoreContext<Format>
```

### `with(discriminator:)`

Return this context with the given discriminator

``` swift
public func with(discriminator: OpenAPI.Discriminator) -> JSONSchema.CoreContext<Format>
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
