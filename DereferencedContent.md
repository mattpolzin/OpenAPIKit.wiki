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

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedContent` if all references in the
content can be found in the given Components Object.

``` swift
public init(_ content: OpenAPI.Content, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingContent`

``` swift
let underlyingContent: OpenAPI.Content
```

### `schema`

``` swift
let schema: DereferencedJSONSchema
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
