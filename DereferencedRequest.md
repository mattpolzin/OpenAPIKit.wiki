# DereferencedRequest

An `OpenAPI.Request` type that guarantees
its `content` is inlined instead of referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedRequest: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `underlyingRequest`

The original `OpenAPI.Request` prior to being dereferenced.

``` swift
public let underlyingRequest: OpenAPI.Request
```

### `content`

The dereferenced map of content for this request.

``` swift
public let content: DereferencedContent.Map
```
