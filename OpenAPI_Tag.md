# OpenAPI.Tag

OpenAPI Spec "Tag Object"

``` swift
public struct Tag: Equatable, CodableVendorExtendable 
```

See [OpenAPI Tag Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#tag-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`, `ExpressibleByStringLiteral`

## Initializers

### `init(name:description:externalDocs:vendorExtensions:)`

``` swift
public init(
            name: String,
            description: String? = nil,
            externalDocs: ExternalDocumentation? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral: String) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `name`

``` swift
public let name: String
```

### `description`

``` swift
public let description: String?
```

### `externalDocs`

``` swift
public let externalDocs: ExternalDocumentation?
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
