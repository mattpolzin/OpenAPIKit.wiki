# DereferencedContentEncoding

An `OpenAPI.Content.Encoding` type that
guarantees its `headers` are inlined instead
of referenced

``` swift
@dynamicMemberLookup public struct DereferencedContentEncoding: Equatable
```

## Inheritance

`Equatable`

## Properties

### `underlyingContentEncoding`

``` swift
let underlyingContentEncoding: OpenAPI.Content.Encoding
```

### `headers`

``` swift
let headers: DereferencedHeader.Map?
```
