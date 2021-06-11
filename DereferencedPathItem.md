# DereferencedPathItem

An `OpenAPI.PathItem` type that guarantees
its `parameters` and operations are inlined instead of
referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedPathItem: Equatable 
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.Path, DereferencedPathItem>
```

## Properties

### `underlyingPathItem`

The original `OpenAPI.PathItem` prior to being dereferenced.

``` swift
public let underlyingPathItem: OpenAPI.PathItem
```

### `parameters`

The dereferenced list of parameters.

``` swift
public let parameters: [DereferencedParameter]
```

### `get`

The dereferenced GET operation, if defined.

``` swift
public let get: DereferencedOperation?
```

### `put`

The dereferenced PUT operation, if defined.

``` swift
public let put: DereferencedOperation?
```

### `post`

The dereferenced POST operation, if defined.

``` swift
public let post: DereferencedOperation?
```

### `delete`

The dereferenced DELETE operation, if defined.

``` swift
public let delete: DereferencedOperation?
```

### `options`

The dereferenced OPTIONS operation, if defined.

``` swift
public let options: DereferencedOperation?
```

### `head`

The dereferenced HEAD operation, if defined.

``` swift
public let head: DereferencedOperation?
```

### `patch`

The dereferenced PATCH operation, if defined.

``` swift
public let patch: DereferencedOperation?
```

### `trace`

The dereferenced TRACE operation, if defined.

``` swift
public let trace: DereferencedOperation?
```

### `endpoints`

Get all endpoints defined at this path.

``` swift
public var endpoints: [Endpoint] 
```

#### Returns

An array of `Endpoints` with the method (i.e. `.get`) and the operation for the method.

## Methods

### `` `for`(_:) ``

Retrieve the operation for the given verb, if one is set for this path.

``` swift
public func `for`(_ verb: OpenAPI.HttpMethod) -> DereferencedOperation? 
```
