# OpenAPI.Header

OpenAPI Spec "Header Object"

``` swift
public struct Header: Equatable, CodableVendorExtendable 
```

See [OpenAPI Header Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#header-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `SchemaContext`

``` swift
public typealias SchemaContext = Parameter.SchemaContext
```

### `Map`

``` swift
public typealias Map = OrderedDictionary<String, Either<JSONReference<OpenAPI.Header>, OpenAPI.Header>>
```

## Initializers

### `init(schemaOrContent:description:required:deprecated:vendorExtensions:)`

``` swift
public init(
            schemaOrContent: Either<SchemaContext, OpenAPI.Content.Map>,
            description: String? = nil,
            required: Bool = false,
            deprecated: Bool = false,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schema:description:required:deprecated:vendorExtensions:)`

``` swift
public init(
            schema: SchemaContext,
            description: String? = nil,
            required: Bool = false,
            deprecated: Bool = false,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schema:description:required:deprecated:vendorExtensions:)`

``` swift
public init(
            schema: JSONSchema,
            description: String? = nil,
            required: Bool = false,
            deprecated: Bool = false,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schemaReference:description:required:deprecated:vendorExtensions:)`

``` swift
public init(
            schemaReference: JSONReference<JSONSchema>,
            description: String? = nil,
            required: Bool = false,
            deprecated: Bool = false,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(content:description:required:deprecated:vendorExtensions:)`

``` swift
public init(
            content: OpenAPI.Content.Map,
            description: String? = nil,
            required: Bool = false,
            deprecated: Bool = false,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `openAPIComponentsKey`

``` swift
public static var openAPIComponentsKey: String 
```

### `openAPIComponentsKeyPath`

``` swift
public static var openAPIComponentsKeyPath: KeyPath<OpenAPI.Components, OpenAPI.ComponentDictionary<Self>> 
```

### `description`

``` swift
public let description: String?
```

### `required`

``` swift
public let required: Bool
```

### `deprecated`

``` swift
public let deprecated: Bool 
```

### `schemaOrContent`

OpenAPI Spec "schema" or "content", which are mutually exclusive.

``` swift
public let schemaOrContent: Either<SchemaContext, OpenAPI.Content.Map>
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
public var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

## Methods

### `_dereferenced(in:following:dereferencedFromComponentNamed:)`

An internal-use method that facilitates reference cycle detection by tracking past references followed
in the course of dereferencing.

``` swift
public func _dereferenced(
        in components: OpenAPI.Components,
        following references: Set<AnyHashable>,
        dereferencedFromComponentNamed name: String?
    ) throws -> DereferencedHeader 
```

For all external-use, see `dereferenced(in:)` (provided by the `LocallyDereferenceable` protocol).
All types that provide a `_dereferenced(in:following:)` implementation have a `dereferenced(in:)`
implementation for free.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
