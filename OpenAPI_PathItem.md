# OpenAPI.PathItem

OpenAPI Spec "Path Item Object"

``` swift
public struct PathItem: Equatable, CodableVendorExtendable
```

See [OpenAPI Path Item Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#path-item-object).

## Inheritance

`CodableVendorExtendable`, `Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.Path, OpenAPI.PathItem>
```

## Initializers

### `init(summary:description:servers:parameters:get:put:post:delete:options:head:patch:trace:vendorExtensions:)`

``` swift
public init(summary: String? = nil, description: String? = nil, servers: [OpenAPI.Server]? = nil, parameters: Parameter.Array = [], get: Operation? = nil, put: Operation? = nil, post: Operation? = nil, delete: Operation? = nil, options: Operation? = nil, head: Operation? = nil, patch: Operation? = nil, trace: Operation? = nil, vendorExtensions: [String: AnyCodable] = [:])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `summary`

``` swift
var summary: String?
```

### `description`

``` swift
var description: String?
```

### `servers`

``` swift
var servers: [OpenAPI.Server]?
```

### `parameters`

``` swift
var parameters: Parameter.Array
```

### `get`

``` swift
var get: Operation?
```

### `put`

``` swift
var put: Operation?
```

### `post`

``` swift
var post: Operation?
```

### `delete`

``` swift
var delete: Operation?
```

### `options`

``` swift
var options: Operation?
```

### `head`

``` swift
var head: Operation?
```

### `patch`

``` swift
var patch: Operation?
```

### `trace`

``` swift
var trace: Operation?
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

### `endpoints`

Get all endpoints defined at this path.

``` swift
var endpoints: [Endpoint]
```

#### Returns

An array of `Endpoints` with the method (i.e. `.get`) and the operation for the method.

## Methods

### `_dereferenced(in:following:)`

Create a `DereferencedPathItem` if all references in the
path item can be found in the given Components Object.

``` swift
public func _dereferenced(in components: OpenAPI.Components, following references: Set<AnyHashable>) throws -> DereferencedPathItem
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `ReferenceError.missingOnLookup(name:​key:​)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

### `get(_:)`

Set the `GET` endpoint operation.

``` swift
public mutating func get(_ op: Operation?)
```

### `put(_:)`

Set the `PUT` endpoint operation.

``` swift
public mutating func put(_ op: Operation?)
```

### `post(_:)`

Set the `POST` endpoint operation.

``` swift
public mutating func post(_ op: Operation?)
```

### `delete(_:)`

Set the `DELETE` endpoint operation.

``` swift
public mutating func delete(_ op: Operation?)
```

### `options(_:)`

Set the `OPTIONS` endpoint operation.

``` swift
public mutating func options(_ op: Operation?)
```

### `head(_:)`

Set the `HEAD` endpoint operation.

``` swift
public mutating func head(_ op: Operation?)
```

### `patch(_:)`

Set the `PATCH` endpoint operation.

``` swift
public mutating func patch(_ op: Operation?)
```

### `trace(_:)`

Set the `TRACE` endpoint operation.

``` swift
public mutating func trace(_ op: Operation?)
```

### `` `for`(_:) ``

Retrieve the operation for the given verb, if one is set for this path.

``` swift
public func `for`(_ verb: OpenAPI.HttpMethod) -> OpenAPI.Operation?
```

### `set(operation:for:)`

Set the operation for the given verb, overwriting any already set operation for the same verb.

``` swift
public mutating func set(operation: OpenAPI.Operation?, for verb: OpenAPI.HttpMethod)
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
