# DereferencedHeader

An `OpenAPI.Header` type that guarantees
its `schemaOrContent` is inlined instead of
referenced.

``` swift
@dynamicMemberLookup public struct DereferencedHeader: Equatable
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<String, DereferencedHeader>
```

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedHeader` if all references in the
header can be found in the given Components Object.

``` swift
public init(_ header: OpenAPI.Header, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingHeader`

The original `OpenAPI.Header` prior to being dereferenced.

``` swift
let underlyingHeader: OpenAPI.Header
```

### `schemaOrContent`

The dereferenced schema or content for the header, only one
of which can apply to a given Header.

``` swift
let schemaOrContent: Either<DereferencedSchemaContext, DereferencedContent.Map>
```
