# OpenAPI.Server.Variable

OpenAPI Spec "Server Variable Object"

``` swift
public struct Variable: Equatable, CodableVendorExtendable
```

See [OpenAPI Server Variable Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#server-variable-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(enum:default:description:vendorExtensions:)`

``` swift
public init(enum: [String] = [], default: String, description: String? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

## Properties

### `` `enum` ``

``` swift
var `enum`: [String]
```

### `` `default` ``

``` swift
var `default`: String
```

### `description`

``` swift
var description: String?
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.
