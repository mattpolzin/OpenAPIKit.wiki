# DereferencedParameter

An `OpenAPI.Parameter` type that guarantees
its `schemaOrContent` is inlined instead of
referenced.

``` swift
@dynamicMemberLookup public struct DereferencedParameter: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedParameter` if all references in the
parameter can be found in the given Components Object.

``` swift
public init(_ parameter: OpenAPI.Parameter, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingParameter`

The original `OpenAPI.Parameter` prior to being dereferenced.

``` swift
let underlyingParameter: OpenAPI.Parameter
```

### `schemaOrContent`

The dereferenced schema or content for the parameter.

``` swift
let schemaOrContent: Either<DereferencedSchemaContext, DereferencedContent.Map>
```

Only one of a "schema" or "content" can apply to any given
parameter.
