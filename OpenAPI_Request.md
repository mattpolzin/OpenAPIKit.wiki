# OpenAPI.Request

OpenAPI Spec "Request Body Object"

``` swift
public struct Request: Equatable, CodableVendorExtendable
```

See [OpenAPI Request Body Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#request-body-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(description:content:required:vendorExtensions:)`

``` swift
public init(description: String? = nil, content: Content.Map, required: Bool = false, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `openAPIComponentsKey`

``` swift
var openAPIComponentsKey: String
```

### `openAPIComponentsKeyPath`

``` swift
var openAPIComponentsKeyPath: KeyPath<OpenAPI.Components, OpenAPI.ComponentDictionary<Self>>
```

### `description`

``` swift
var description: String?
```

### `content`

``` swift
var content: Content.Map
```

### `required`

``` swift
var required: Bool
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
