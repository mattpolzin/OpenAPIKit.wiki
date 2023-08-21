# OpenAPI.Content

OpenAPI Spec "Media Type Object"

``` swift
public struct Content: Equatable, CodableVendorExtendable 
```

See [OpenAPI Media Type Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#media-type-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.ContentType, OpenAPI.Content>
```

## Initializers

### `init(schema:example:encoding:vendorExtensions:)`

Create `Content` with a schema, a reference to a schema, or no
schema at all and optionally provide a single example.

``` swift
public init(
            schema: Either<JSONReference<JSONSchema>, JSONSchema>?,
            example: AnyCodable? = nil,
            encoding: OrderedDictionary<String, Encoding>? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schemaReference:example:encoding:vendorExtensions:)`

Create `Content` with a reference to a schema and optionally
provide a single example.

``` swift
public init(
            schemaReference: JSONReference<JSONSchema>,
            example: AnyCodable? = nil,
            encoding: OrderedDictionary<String, Encoding>? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schema:example:encoding:vendorExtensions:)`

Create `Content` with a schema and optionally provide a single
example.

``` swift
public init(
            schema: JSONSchema,
            example: AnyCodable? = nil,
            encoding: OrderedDictionary<String, Encoding>? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schema:examples:encoding:vendorExtensions:)`

Create `Content` with a schema, a reference to a schema, or no
schema at all and optionally provide a map of examples.

``` swift
public init(
            schema: Either<JSONReference<JSONSchema>, JSONSchema>?,
            examples: Example.Map?,
            encoding: OrderedDictionary<String, Encoding>? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schemaReference:examples:encoding:vendorExtensions:)`

Create `Content` with a reference to a schema and optionally
provide a map of examples.

``` swift
public init(
            schemaReference: JSONReference<JSONSchema>,
            examples: Example.Map?,
            encoding: OrderedDictionary<String, Encoding>? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(schema:examples:encoding:vendorExtensions:)`

Create `Content` with a schema and optionally provide a map
of examples.

``` swift
public init(
            schema: JSONSchema,
            examples: Example.Map?,
            encoding: OrderedDictionary<String, Encoding>? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `schema`

``` swift
public var schema: Either<JSONReference<JSONSchema>, JSONSchema>?
```

### `example`

``` swift
public var example: AnyCodable?
```

### `examples`

``` swift
public var examples: Example.Map?
```

### `encoding`

``` swift
public var encoding: OrderedDictionary<String, Encoding>?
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

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

### `_dereferenced(in:following:dereferencedFromComponentNamed:)`

An internal-use method that facilitates reference cycle detection by tracking past references followed
in the course of dereferencing.

``` swift
public func _dereferenced(
        in components: OpenAPI.Components,
        following references: Set<AnyHashable>,
        dereferencedFromComponentNamed name: String?
    ) throws -> DereferencedContent 
```

For all external-use, see `dereferenced(in:)` (provided by the `LocallyDereferenceable` protocol).
All types that provide a `_dereferenced(in:following:)` implementation have a `dereferenced(in:)`
implementation for free.
