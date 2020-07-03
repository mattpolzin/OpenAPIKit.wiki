# DereferencedSchemaContext

A `SchemaContext` type that guarantees its
`schema` and `examples` are inlined instead
of referenced.

``` swift
@dynamicMemberLookup public struct DereferencedSchemaContext: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedSchemaContext` if all references in the
content can be found in the given Components Object.

``` swift
public init(_ schemaContext: OpenAPI.Parameter.SchemaContext, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingSchemaContext`

The original `OpenAPI.Parameter.SchemaContext` prior to being dereferenced.

``` swift
let underlyingSchemaContext: OpenAPI.Parameter.SchemaContext
```

### `schema`

The dereferenced schema.

``` swift
let schema: DereferencedJSONSchema
```

### `examples`

The dereferenced examples (if defined).

``` swift
let examples: OrderedDictionary<String, OpenAPI.Example>?
```

### `example`

The dereferenced example (if defined).

``` swift
let example: AnyCodable?
```

This will expose the first example in the `examples`
property if that is defined. OpenAPI also allows defining
a single `example` which results in this property being
non-`nil` while the `examples` property is `nil`.
