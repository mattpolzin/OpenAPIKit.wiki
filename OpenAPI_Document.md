# OpenAPI.Document

The root of an OpenAPI 3.0 document.

``` swift
public struct Document: Equatable, CodableVendorExtendable
```

See [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(openAPIVersion:info:servers:paths:components:security:tags:externalDocs:vendorExtensions:)`

``` swift
public init(openAPIVersion: Version = .v3_0_0, info: Info, servers: [Server], paths: PathItem.Map, components: Components, security: [SecurityRequirement] = [], tags: [Tag]? = nil, externalDocs: ExternalDocumentation? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `openAPIVersion`

``` swift
var openAPIVersion: Version
```

### `info`

``` swift
var info: Info
```

### `servers`

``` swift
var servers: [Server]
```

### `paths`

``` swift
var paths: PathItem.Map
```

### `components`

``` swift
var components: Components
```

### `security`

``` swift
var security: [SecurityRequirement]
```

### `tags`

``` swift
var tags: [Tag]?
```

### `externalDocs`

``` swift
var externalDocs: ExternalDocumentation?
```

### `allOperationIds`

Retrieve an array of all Operation Ids defined by
this API. These Ids are guaranteed to be unique by
the OpenAPI Specification.

``` swift
var allOperationIds: [String]
```

See [Operation Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#operation-object) in the specifcation.

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

### `routes`

Get all routes for this document.

``` swift
var routes: [Route]
```

#### Returns

An Array of `Routes` with the path and the definition of the route.

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `validate(using:)`

Validate this `OpenAPI.Document`.

``` swift
public func validate(using validator: Validator = .init()) throws
```

#### Parameters

  - validator: - validator: Validator to use. By default, a validator that just asserts requirements of the OpenAPI Specification will be used.

#### Throws

`ValidationErrors` if any validations failed. `EncodingError` if encoding failed for a structural reason.
