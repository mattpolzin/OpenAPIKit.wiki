# OpenAPI.Document.Info.License

OpenAPI Spec "License Object"

``` swift
public struct License: Equatable, CodableVendorExtendable
```

See [OpenAPI License Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#license-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(name:url:vendorExtensions:)`

``` swift
public init(name: String, url: URL? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

## Properties

### `name`

``` swift
let name: String
```

### `url`

``` swift
let url: URL?
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.
