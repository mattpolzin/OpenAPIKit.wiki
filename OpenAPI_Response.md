# OpenAPI.Response

OpenAPI Spec "Response Object"

``` swift
public struct Response: Equatable, CodableVendorExtendable 
```

See [OpenAPI Response Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#response-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<StatusCode, Either<JSONReference<OpenAPI.Response>, OpenAPI.Response>>
```

## Initializers

### `init(description:headers:content:links:vendorExtensions:)`

``` swift
public init(
            description: String,
            headers: Header.Map? = nil,
            content: Content.Map = [:],
            links: Link.Map = [:],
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
public var description: String
```

### `headers`

``` swift
public var headers: Header.Map?
```

### `content`

``` swift
public var content: Content.Map
```

### `links`

``` swift
public var links: Link.Map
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
    ) throws -> DereferencedResponse 
```

For all external-use, see `dereferenced(in:)` (provided by the `LocallyDereferenceable` protocol).
All types that provide a `_dereferenced(in:following:)` implementation have a `dereferenced(in:)`
implementation for free.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
