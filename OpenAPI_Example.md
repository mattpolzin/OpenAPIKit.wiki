# OpenAPI.Example

OpenAPI Spec "Example Object"

``` swift
public struct Example: Equatable, CodableVendorExtendable 
```

See [OpenAPI Example Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#example-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<String, Either<JSONReference<OpenAPI.Example>, OpenAPI.Example>>
```

## Initializers

### `init(summary:description:value:vendorExtensions:)`

``` swift
public init(
            summary: String? = nil,
            description: String? = nil,
            value: Either<URL, AnyCodable>,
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

### `summary`

``` swift
public let summary: String?
```

### `description`

``` swift
public let description: String?
```

### `value`

Represents the OpenAPI `externalValue` as a URL *or*
the OpenAPI `value` as `AnyCodable`.

``` swift
public let value: Either<URL, AnyCodable>
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
public let vendorExtensions: [String: AnyCodable]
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

Examples do not contain any references but for convenience
they can be "dereferenced" to themselves.

``` swift
public func _dereferenced(
        in components: OpenAPI.Components,
        following references: Set<AnyHashable>,
        dereferencedFromComponentNamed name: String?
    ) throws -> OpenAPI.Example
```
