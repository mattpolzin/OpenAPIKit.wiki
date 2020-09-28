# OpenAPI.SecurityScheme

OpenAPI Spec "Security Scheme Object"

``` swift
public struct SecurityScheme: Equatable, CodableVendorExtendable
```

See [OpenAPI Security Scheme Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#security-scheme-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Initializers

### `init(type:description:vendorExtensions:)`

``` swift
public init(type: SecurityType, description: String? = nil, vendorExtensions: [String: AnyCodable] = [:])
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

### `type`

``` swift
var type: SecurityType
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

## Methods

### `apiKey(name:location:description:)`

``` swift
public static func apiKey(name: String, location: Location, description: String? = nil) -> SecurityScheme
```

### `http(scheme:bearerFormat:description:)`

``` swift
public static func http(scheme: String, bearerFormat: String? = nil, description: String? = nil) -> SecurityScheme
```

### `oauth2(flows:description:)`

``` swift
public static func oauth2(flows: OAuthFlows, description: String? = nil) -> SecurityScheme
```

### `openIdConnect(url:description:)`

``` swift
public static func openIdConnect(url: URL, description: String? = nil) -> SecurityScheme
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `decodeAPIKey(from:)`

``` swift
internal static func decodeAPIKey(from container: KeyedDecodingContainer<OpenAPI.SecurityScheme.CodingKeys>) throws -> (name: String, location: Location)
```

### `decodeHTTP(from:)`

``` swift
internal static func decodeHTTP(from container: KeyedDecodingContainer<OpenAPI.SecurityScheme.CodingKeys>) throws -> (scheme: String, bearerFormat: String?)
```

### `dereferenced(in:)`

Security Schemes do not contain any references but for convenience
they can be "dereferenced" to themselves.

``` swift
public func dereferenced(in components: OpenAPI.Components) throws -> OpenAPI.SecurityScheme
```
