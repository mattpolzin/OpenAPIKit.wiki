# OpenAPI.Request

OpenAPI Spec "Request Body Object"

``` swift
public struct Request: Equatable, CodableVendorExtendable 
```

See [OpenAPI Request Body Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#request-body-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Initializers

### `init(description:content:required:vendorExtensions:)`

``` swift
public init(
            description: String? = nil,
            content: Content.Map,
            required: Bool = false,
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
public var description: String?
```

### `content`

``` swift
public var content: Content.Map
```

### `required`

``` swift
public var required: Bool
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
    ) throws -> DereferencedRequest 
```

For all external-use, see `dereferenced(in:)` (provided by the `LocallyDereferenceable` protocol).
All types that provide a `_dereferenced(in:following:)` implementation have a `dereferenced(in:)`
implementation for free.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
