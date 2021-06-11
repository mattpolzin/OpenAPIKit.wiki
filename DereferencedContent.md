# DereferencedContent

An `OpenAPI.Content` type that guarantees
its `schema`, `encoding`, and `examples` are
inlined instead of referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedContent: Equatable 
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<OpenAPI.ContentType, DereferencedContent>
```

## Properties

### `underlyingContent`

``` swift
public let underlyingContent: OpenAPI.Content
```

### `schema`

``` swift
public let schema: DereferencedJSONSchema?
```

### `examples`

``` swift
public let examples: OrderedDictionary<String, OpenAPI.Example>?
```

### `example`

``` swift
public let example: AnyCodable?
```

### `encoding`

``` swift
public let encoding: OrderedDictionary<String, DereferencedContentEncoding>?
```
