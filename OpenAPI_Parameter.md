# OpenAPI.Parameter

OpenAPI Spec "Parameter Object"

``` swift
public struct Parameter: Equatable, CodableVendorExtendable
```

See [OpenAPI Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#parameter-object).

## Inheritance

`CodableVendorExtendable`, [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Array`

An array of parameters that are `Either` `Parameters` or references to parameters.

``` swift
public typealias Array = [Either<JSONReference<OpenAPI.Parameter>, OpenAPI.Parameter>]
```

## Initializers

### `init(name:context:schemaOrContent:description:deprecated:vendorExtensions:)`

``` swift
public init(name: String, context: Context, schemaOrContent: Either<SchemaContext, OpenAPI.Content.Map>, description: String? = nil, deprecated: Bool = false, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(name:context:schema:description:deprecated:vendorExtensions:)`

``` swift
public init(name: String, context: Context, schema: SchemaContext, description: String? = nil, deprecated: Bool = false, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(name:context:schema:description:deprecated:vendorExtensions:)`

``` swift
public init(name: String, context: Context, schema: JSONSchema, description: String? = nil, deprecated: Bool = false, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(name:context:schemaReference:description:deprecated:vendorExtensions:)`

``` swift
public init(name: String, context: Context, schemaReference: JSONReference<JSONSchema>, description: String? = nil, deprecated: Bool = false, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(name:context:content:description:deprecated:vendorExtensions:)`

``` swift
public init(name: String, context: Context, content: OpenAPI.Content.Map, description: String? = nil, deprecated: Bool = false, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `openAPIComponentsKey`

``` swift
var openAPIComponentsKey: String
```

### `openAPIComponentsKeyPath`

``` swift
var openAPIComponentsKeyPath: KeyPath<OpenAPI.Components, OpenAPI.ComponentDictionary<Self>>
```

### `name`

``` swift
var name: String
```

### `context`

OpenAPI Spec "in" property determines the `Context`.

``` swift
var context: Context
```

### `description`

``` swift
var description: String?
```

### `deprecated`

``` swift
var deprecated: Bool
```

### `schemaOrContent`

OpenAPI Spec "content" or "schema" properties.

``` swift
var schemaOrContent: Either<SchemaContext, OpenAPI.Content.Map>
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

### `required`

``` swift
var required: Bool
```

### `location`

``` swift
var location: Context.Location
```

## Methods

### `_dereferenced(in:following:)`

Create a `DereferencedParameter` if all references in the
parameter can be found in the given Components Object.

``` swift
public func _dereferenced(in components: OpenAPI.Components, following references: Set<AnyHashable>) throws -> DereferencedParameter
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `ReferenceError.missingOnLookup(name:​key:​)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
