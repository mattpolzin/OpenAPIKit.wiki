# OpenAPI.Response

OpenAPI Spec "Response Object"

``` swift
public struct Response: Equatable, CodableVendorExtendable
```

See [OpenAPI Response Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#response-object).

## Inheritance

`CodableVendorExtendable`, [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<StatusCode, Either<JSONReference<OpenAPI.Response>, OpenAPI.Response>>
```

## Initializers

### `init(description:headers:content:vendorExtensions:)`

``` swift
public init(description: String, headers: Header.Map? = nil, content: Content.Map = [:], vendorExtensions: [String: AnyCodable] = [:])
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

### `description`

``` swift
var description: String
```

### `headers`

``` swift
var headers: Header.Map?
```

### `content`

``` swift
var content: Content.Map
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

### `_dereferenced(in:following:)`

Create a `DereferencedResponse` if all references in the
response can be found in the given Components Object.

``` swift
public func _dereferenced(in components: OpenAPI.Components, following references: Set<AnyHashable>) throws -> DereferencedResponse
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `ReferenceError.missingOnLookup(name:​key:​)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
