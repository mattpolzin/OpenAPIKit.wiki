# DereferencedContentEncoding

An `OpenAPI.Content.Encoding` type that
guarantees its `headers` are inlined instead
of referenced

``` swift
@dynamicMemberLookup public struct DereferencedContentEncoding: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedContentEncoding` if all references in the
content can be found in the given Components Object.

``` swift
public init(_ contentEncoding: OpenAPI.Content.Encoding, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingContentEncoding`

``` swift
let underlyingContentEncoding: OpenAPI.Content.Encoding
```

### `headers`

``` swift
let headers: DereferencedHeader.Map?
```
