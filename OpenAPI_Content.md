# OpenAPI.Content

OpenAPI Spec "Media Type Object"

``` swift
public struct Content: Equatable, CodableVendorExtendable
```

See [OpenAPI Media Type Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#media-type-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.ContentType, OpenAPI.Content>
```

## Initializers

### `init(schema:example:encoding:vendorExtensions:)`

``` swift
public init(schema: Either<JSONReference<JSONSchema>, JSONSchema>, example: AnyCodable? = nil, encoding: OrderedDictionary<String, Encoding>? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(schemaReference:example:encoding:vendorExtensions:)`

``` swift
public init(schemaReference: JSONReference<JSONSchema>, example: AnyCodable? = nil, encoding: OrderedDictionary<String, Encoding>? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(schema:example:encoding:vendorExtensions:)`

``` swift
public init(schema: JSONSchema, example: AnyCodable? = nil, encoding: OrderedDictionary<String, Encoding>? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(schema:examples:encoding:vendorExtensions:)`

``` swift
public init(schema: Either<JSONReference<JSONSchema>, JSONSchema>, examples: Example.Map?, encoding: OrderedDictionary<String, Encoding>? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(schemaReference:examples:encoding:vendorExtensions:)`

``` swift
public init(schemaReference: JSONReference<JSONSchema>, examples: Example.Map?, encoding: OrderedDictionary<String, Encoding>? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(schema:examples:encoding:vendorExtensions:)`

``` swift
public init(schema: JSONSchema, examples: Example.Map?, encoding: OrderedDictionary<String, Encoding>? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `schema`

``` swift
var schema: Either<JSONReference<JSONSchema>, JSONSchema>
```

### `example`

``` swift
var example: AnyCodable?
```

### `examples`

``` swift
var examples: Example.Map?
```

### `encoding`

``` swift
var encoding: OrderedDictionary<String, Encoding>?
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

## Methods

### `firstExample(from:)`

Pulls the first (inlined, not referenced) example found
in the example dictionary given.

``` swift
internal static func firstExample(from exampleDict: OpenAPI.Example.Map) -> AnyCodable?
```

Operates on a dictionary with values that may be either
an Example or a reference to and example.

### `firstExample(from:)`

Pulls the first example found in the example dictionary
given.

``` swift
internal static func firstExample(from exampleDict: OrderedDictionary<String, OpenAPI.Example>) -> AnyCodable?
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
