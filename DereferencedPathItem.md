# DereferencedPathItem

An `OpenAPI.PathItem` type that guarantees
its `parameters` and operations are inlined instead of
referenced.

``` swift
@dynamicMemberLookup public struct DereferencedPathItem: Equatable
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.Path, DereferencedPathItem>
```

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedPathItem` if all references in the
path item can be found in the given Components Object.

``` swift
public init(_ pathItem: OpenAPI.PathItem, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingPathItem`

The original `OpenAPI.PathItem` prior to being dereferenced.

``` swift
let underlyingPathItem: OpenAPI.PathItem
```

### `parameters`

The dereferenced list of parameters.

``` swift
let parameters: [DereferencedParameter]
```

### `get`

The dereferenced GET operation, if defined.

``` swift
let get: DereferencedOperation?
```

### `put`

The dereferenced PUT operation, if defined.

``` swift
let put: DereferencedOperation?
```

### `post`

The dereferenced POST operation, if defined.

``` swift
let post: DereferencedOperation?
```

### `delete`

The dereferenced DELETE operation, if defined.

``` swift
let delete: DereferencedOperation?
```

### `options`

The dereferenced OPTIONS operation, if defined.

``` swift
let options: DereferencedOperation?
```

### `head`

The dereferenced HEAD operation, if defined.

``` swift
let head: DereferencedOperation?
```

### `patch`

The dereferenced PATCH operation, if defined.

``` swift
let patch: DereferencedOperation?
```

### `trace`

The dereferenced TRACE operation, if defined.

``` swift
let trace: DereferencedOperation?
```

### `endpoints`

Get all endpoints defined at this path.

``` swift
var endpoints: [Endpoint]
```

#### Returns

An array of `Endpoints` with the method (i.e. `.get`) and the operation for the method.

## Methods

### `` `for`(_:) ``

Retrieve the operation for the given verb, if one is set for this path.

``` swift
public func `for`(_ verb: OpenAPI.HttpMethod) -> DereferencedOperation?
```
