# OpenAPI.Document.Info

OpenAPI Spec "Info Object"

``` swift
public struct Info: Equatable, CodableVendorExtendable
```

See [OpenAPI Info Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#info-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(title:description:termsOfService:contact:license:version:vendorExtensions:)`

``` swift
public init(title: String, description: String? = nil, termsOfService: URL? = nil, contact: Contact? = nil, license: License? = nil, version: String, vendorExtensions: [String: AnyCodable] = [:])
```

## Properties

### `title`

``` swift
let title: String
```

### `description`

``` swift
let description: String?
```

### `termsOfService`

``` swift
let termsOfService: URL?
```

### `contact`

``` swift
let contact: Contact?
```

### `license`

``` swift
let license: License?
```

### `version`

``` swift
let version: String
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.
