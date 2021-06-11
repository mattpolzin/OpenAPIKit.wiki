# DereferencedContentEncoding

An `OpenAPI.Content.Encoding` type that
guarantees its `headers` are inlined instead
of referenced

``` swift
@dynamicMemberLookup
public struct DereferencedContentEncoding: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `underlyingContentEncoding`

``` swift
public let underlyingContentEncoding: OpenAPI.Content.Encoding
```

### `headers`

``` swift
public let headers: DereferencedHeader.Map?
```
