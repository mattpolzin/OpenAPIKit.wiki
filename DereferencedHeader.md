# DereferencedHeader

An `OpenAPI.Header` type that guarantees
its `schemaOrContent` is inlined instead of
referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedHeader: Equatable 
```

## Inheritance

`Equatable`

## Nested Type Aliases

### `Map`

``` swift
public typealias Map = OrderedDictionary<String, DereferencedHeader>
```

## Properties

### `underlyingHeader`

The original `OpenAPI.Header` prior to being dereferenced.

``` swift
public let underlyingHeader: OpenAPI.Header
```

### `schemaOrContent`

The dereferenced schema or content for the header, only one
of which can apply to a given Header.

``` swift
public let schemaOrContent: Either<DereferencedSchemaContext, DereferencedContent.Map>
```
