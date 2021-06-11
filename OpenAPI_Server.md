# OpenAPI.Server

OpenAPI Spec "Server Object"

``` swift
public struct Server: Equatable, CodableVendorExtendable 
```

See [OpenAPI Server Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#server-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(url:description:variables:vendorExtensions:)`

Create an OpenAPI Server Object.

``` swift
public init(
            url: URL,
            description: String? = nil,
            variables: OrderedDictionary<String, Variable> = [:],
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(urlTemplate:description:variables:vendorExtensions:)`

Create an OpenAPI Server Object with a URL containing
variables that can change depending on the context in
which the API is invoked,

``` swift
public init(
            urlTemplate: URLTemplate,
            description: String? = nil,
            variables: OrderedDictionary<String, Variable> = [:],
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `urlTemplate`

OpenAPI Server URLs can have variable placeholders in them.
The `urlTemplate` can be asked for a well-formed Foundation
`URL` if all variables in it have been replaced by constant values.

``` swift
public let urlTemplate: URLTemplate
```

### `description`

``` swift
public let description: String?
```

### `variables`

A map from the names of variables found in the `urlTemplate` to
descriptions, allowed values, and defaults.

``` swift
public let variables: OrderedDictionary<String, Variable>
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
