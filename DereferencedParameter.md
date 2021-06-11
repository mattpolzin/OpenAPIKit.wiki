# DereferencedParameter

An `OpenAPI.Parameter` type that guarantees
its `schemaOrContent` is inlined instead of
referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedParameter: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `underlyingParameter`

The original `OpenAPI.Parameter` prior to being dereferenced.

``` swift
public let underlyingParameter: OpenAPI.Parameter
```

### `schemaOrContent`

The dereferenced schema or content for the parameter.

``` swift
public let schemaOrContent: Either<DereferencedSchemaContext, DereferencedContent.Map>
```

Only one of a "schema" or "content" can apply to any given
parameter.
