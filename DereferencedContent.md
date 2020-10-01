# DereferencedContent

An `OpenAPI.Content` type that guarantees
its `schema`, `encoding`, and `examples` are
inlined instead of referenced.

``` swift
@dynamicMemberLookup public struct DereferencedContent: Equatable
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
let underlyingContent: OpenAPI.Content
```

### `schema`

``` swift
let schema: DereferencedJSONSchema?
```

### `examples`

``` swift
let examples: OrderedDictionary<String, OpenAPI.Example>?
```

### `example`

``` swift
let example: AnyCodable?
```

### `encoding`

``` swift
let encoding: OrderedDictionary<String, DereferencedContentEncoding>?
```
