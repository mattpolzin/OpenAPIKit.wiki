# DereferencedResponse

An `OpenAPI.Response` type that guarantees
its `headers` and `content` are inlined instead of
referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedResponse: Equatable 
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.Response.StatusCode, DereferencedResponse>
```

## Properties

### `underlyingResponse`

The original `OpenAPI.Response` prior to being dereferenced.

``` swift
public let underlyingResponse: OpenAPI.Response
```

### `headers`

The map of dereferenced headers for this response.

``` swift
public let headers: DereferencedHeader.Map?
```

### `content`

The map of dereferenced content for this response.

``` swift
public let content: DereferencedContent.Map
```
