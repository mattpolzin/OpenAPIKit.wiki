# OpenAPI.ExternalDocumentation

OpenAPI Spec "External Documentation Object"

``` swift
public struct ExternalDocumentation: Equatable, CodableVendorExtendable 
```

See [OpenAPI External Documentation Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#external-documentation-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(description:url:vendorExtensions:)`

``` swift
public init(
            description: String? = nil,
            url: URL,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `description`

``` swift
public var description: String?
```

### `url`

``` swift
public var url: URL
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
