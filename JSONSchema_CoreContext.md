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
public init(
            format: Format = .unspecified,
            required: Bool = true,
            nullable: Bool? = nil,
            permissions: Permissions? = nil,
            deprecated: Bool? = nil,
            title: String? = nil,
            description: String? = nil,
            discriminator: OpenAPI.Discriminator? = nil,
            externalDocs: OpenAPI.ExternalDocumentation? = nil,
            allowedValues: [AnyCodable]? = nil,
            defaultValue: AnyCodable? = nil,
            example: AnyCodable? = nil
        ) 
```

### `init(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:defaultValue:example:)`

``` swift
public init(
            format: Format = .unspecified,
            required: Bool = true,
            nullable: Bool? = nil,
            permissions: Permissions? = nil,
            deprecated: Bool? = nil,
            title: String? = nil,
            description: String? = nil,
            discriminator: OpenAPI.Discriminator? = nil,
            externalDocs: OpenAPI.ExternalDocumentation? = nil,
            allowedValues: [AnyCodable]? = nil,
            defaultValue: AnyCodable? = nil,
            example: String
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `format`

``` swift
public let format: Format
```

### `required`

``` swift
public let required: Bool 
```

### `title`

``` swift
public let title: String?
```

### `description`

``` swift
public let description: String?
```

### `externalDocs`

``` swift
public let externalDocs: OpenAPI.ExternalDocumentation?
```

### `discriminator`

``` swift
public let discriminator: OpenAPI.Discriminator?
```

### `allowedValues`

``` swift
public let allowedValues: [AnyCodable]?
```

### `defaultValue`

``` swift
public let defaultValue: AnyCodable?
```

### `example`

``` swift
public let example: AnyCodable?
```

### `nullable`

``` swift
public var nullable: Bool 
```

### `permissions`

``` swift
public var permissions: Permissions 
```

### `deprecated`

``` swift
public var deprecated: Bool 
```

### `formatString`

``` swift
public var formatString: String? 
```

### `readOnly`

``` swift
public var readOnly: Bool 
```

### `writeOnly`

``` swift
public var writeOnly: Bool 
```

### `isEmpty`

``` swift
public var isEmpty: Bool 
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
