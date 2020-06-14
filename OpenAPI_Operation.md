# OpenAPI.Operation

OpenAPI Spec "Operation Object"

``` swift
public struct Operation: Equatable, CodableVendorExtendable
```

See [OpenAPI Operation Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#operation-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(tags:summary:description:externalDocs:operationId:parameters:requestBody:responses:deprecated:security:servers:vendorExtensions:)`

``` swift
public init(tags: [String]? = nil, summary: String? = nil, description: String? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, operationId: String? = nil, parameters: Parameter.Array = [], requestBody: Either<JSONReference<OpenAPI.Request>, OpenAPI.Request>, responses: OpenAPI.Response.Map, deprecated: Bool = false, security: [OpenAPI.SecurityRequirement]? = nil, servers: [OpenAPI.Server]? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(tags:summary:description:externalDocs:operationId:parameters:requestBody:responses:deprecated:security:servers:vendorExtensions:)`

``` swift
public init(tags: [String]? = nil, summary: String? = nil, description: String? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, operationId: String? = nil, parameters: Parameter.Array = [], requestBody: OpenAPI.Request? = nil, responses: OpenAPI.Response.Map, deprecated: Bool = false, security: [OpenAPI.SecurityRequirement]? = nil, servers: [OpenAPI.Server]? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(tags:summary:description:externalDocs:operationId:parameters:requestBody:responses:deprecated:security:servers:vendorExtensions:)`

``` swift
public init(tags: String, summary: String? = nil, description: String? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, operationId: String? = nil, parameters: Parameter.Array = [], requestBody: OpenAPI.Request? = nil, responses: OpenAPI.Response.Map, deprecated: Bool = false, security: [OpenAPI.SecurityRequirement]? = nil, servers: [OpenAPI.Server]? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `tags`

``` swift
var tags: [String]?
```

### `summary`

``` swift
var summary: String?
```

### `description`

``` swift
var description: String?
```

### `externalDocs`

``` swift
var externalDocs: OpenAPI.ExternalDocumentation?
```

### `operationId`

``` swift
var operationId: String?
```

### `parameters`

``` swift
var parameters: Parameter.Array
```

### `requestBody`

``` swift
var requestBody: Either<JSONReference<OpenAPI.Request>, OpenAPI.Request>?
```

### `responses`

``` swift
var responses: OpenAPI.Response.Map
```

### `deprecated`

``` swift
var deprecated: Bool
```

### `security`

``` swift
var security: [OpenAPI.SecurityRequirement]?
```

### `servers`

``` swift
var servers: [OpenAPI.Server]?
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

### `responseOutcomes`

Get all response outcomes for this operation.

``` swift
var responseOutcomes: [ResponseOutcome]
```

#### Returns

An array of `ResponseOutcomes` with the status and the response for the status.

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
