# OpenAPI.Document.Info.Contact

OpenAPI Spec "Contact Object"

``` swift
public struct Contact: Equatable, CodableVendorExtendable
```

See [OpenAPI Contact Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#contact-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(name:url:email:vendorExtensions:)`

``` swift
public init(name: String? = nil, url: URL? = nil, email: String? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

## Properties

### `name`

``` swift
let name: String?
```

### `url`

``` swift
let url: URL?
```

### `email`

``` swift
let email: String?
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.
