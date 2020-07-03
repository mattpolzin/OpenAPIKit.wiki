# DereferencedResponse

An `OpenAPI.Response` type that guarantees
its `headers` and `content` are inlined instead of
referenced.

``` swift
@dynamicMemberLookup public struct DereferencedResponse: Equatable
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.Response.StatusCode, DereferencedResponse>
```

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedResponse` if all references in the
response can be found in the given Components Object.

``` swift
public init(_ response: OpenAPI.Response, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingResponse`

The original `OpenAPI.Response` prior to being dereferenced.

``` swift
let underlyingResponse: OpenAPI.Response
```

### `headers`

The map of dereferenced headers for this response.

``` swift
let headers: DereferencedHeader.Map?
```

### `content`

The map of dereferenced content for this response.

``` swift
let content: DereferencedContent.Map
```
