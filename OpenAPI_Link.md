# OpenAPI.Link

OpenAPI Spec "Link Object"

``` swift
public struct Link: Equatable, CodableVendorExtendable 
```

See [OpenAPI Link Object](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.1.0.md#link-object).

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), [`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<String, Either<JSONReference<OpenAPI.Link>, OpenAPI.Link>>
```

## Initializers

### `init(operation:parameters:requestBody:description:server:vendorExtensions:)`

``` swift
public init(
            operation: Either<URL, String>,
            parameters: OrderedDictionary<String, Either<RuntimeExpression, AnyCodable>> = [:],
            requestBody: Either<RuntimeExpression, AnyCodable>? = nil,
            description: String? = nil,
            server: Server? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(operationId:parameters:requestBody:description:server:vendorExtensions:)`

Create a Link by referring to an `operationId` of some `Operation` elsewhere
in the same document.

``` swift
public init(
            operationId: String,
            parameters: OrderedDictionary<String, Either<RuntimeExpression, AnyCodable>> = [:],
            requestBody: Either<RuntimeExpression, AnyCodable>? = nil,
            description: String? = nil,
            server: Server? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(operationRef:parameters:requestBody:description:server:vendorExtensions:)`

Create a Link by referring to an `operationRef` pointing to an `Operation`
either in the same document or elsewhere.

``` swift
public init(
            operationRef: URL,
            parameters: OrderedDictionary<String, Either<RuntimeExpression, AnyCodable>> = [:],
            requestBody: Either<RuntimeExpression, AnyCodable>? = nil,
            description: String? = nil,
            server: Server? = nil,
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `openAPIComponentsKey`

``` swift
public static var openAPIComponentsKey: String 
```

### `openAPIComponentsKeyPath`

``` swift
public static var openAPIComponentsKeyPath: KeyPath<OpenAPI.Components, OpenAPI.ComponentDictionary<Self>> 
```

### `operation`

The **OpenAPI**` `operationRef`or`operationId`field, depending on whether a`URL`of a remote or local Operation Object or a`operationId\` (String) of an
operation defined in the same document is given.

``` swift
public let operation: Either<URL, String>
```

### `parameters`

A map from parameter names to either runtime expressions that evaluate to values or
constant values (`AnyCodable`).

``` swift
public let parameters: OrderedDictionary<String, Either<RuntimeExpression, AnyCodable>>
```

See the docuemntation for the [OpenAPI Link Object](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.1.0.md#link-object) for more details.

Empty dictionaries will be omitted from encoding.

### `requestBody`

A literal value or expression to use as a request body when calling the target operation.

``` swift
public let requestBody: Either<RuntimeExpression, AnyCodable>?
```

### `description`

``` swift
public var description: String?
```

### `server`

``` swift
public let server: Server?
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
