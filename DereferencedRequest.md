# DereferencedRequest

An `OpenAPI.Request` type that guarantees
its `content` is inlined instead of referenced.

``` swift
@dynamicMemberLookup public struct DereferencedRequest: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedRequest` if all references in the
request can be found in the given Components Object.

``` swift
public init(_ request: OpenAPI.Request, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingRequest`

The original `OpenAPI.Request` prior to being dereferenced.

``` swift
let underlyingRequest: OpenAPI.Request
```

### `content`

The dereferenced map of content for this request.

``` swift
let content: DereferencedContent.Map
```
