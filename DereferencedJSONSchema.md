# DereferencedJSONSchema

A `JSONSchema` type that guarantees none of its
nodes are references.

``` swift
@dynamicMemberLookup public enum DereferencedJSONSchema
```

## Inheritance

`Equatable`, [`JSONSchemaContext`](./JSONSchemaContext)

## Nested Type Aliases

### `Context`

``` swift
public typealias Context<Format: OpenAPIFormat> = JSONSchema.Context<Format>
```

### `NumericContext`

``` swift
public typealias NumericContext = JSONSchema.NumericContext
```

### `IntegerContext`

``` swift
public typealias IntegerContext = JSONSchema.IntegerContext
```

### `StringContext`

``` swift
public typealias StringContext = JSONSchema.StringContext
```

## Initializers

### `init?(_:)`

Create a `DereferencedJSONSchema` if possible.

``` swift
internal init?(_ jsonSchema: JSONSchema)
```

If the `JSONSchema` passed to this initializer has any `references`
this initializer will return `nil`.

Use the `init(jsonSchema:resolvingIn:)` initializer to resolve
references to schemas in the Components Object when possible.

### `init(_:resolvingIn:)`

Create a `DereferencedJSONSchema` if all references in the
schema can be found in the given Components Object.

``` swift
internal init(_ jsonSchema: JSONSchema, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Enumeration Cases

### `boolean`

``` swift
case boolean(: Context<JSONTypeFormat.BooleanFormat>)
```

### `object`

``` swift
case object(: Context<JSONTypeFormat.ObjectFormat>, : ObjectContext)
```

### `array`

``` swift
case array(: Context<JSONTypeFormat.ArrayFormat>, : ArrayContext)
```

### `number`

``` swift
case number(: Context<JSONTypeFormat.NumberFormat>, : NumericContext)
```

### `integer`

``` swift
case integer(: Context<JSONTypeFormat.IntegerFormat>, : IntegerContext)
```

### `string`

``` swift
case string(: Context<JSONTypeFormat.StringFormat>, : StringContext)
```

### `all`

``` swift
case all(of: [JSONSchemaFragment], discriminator: OpenAPI.Discriminator?)
```

### `one`

``` swift
case one(of: [DereferencedJSONSchema], discriminator: OpenAPI.Discriminator?)
```

### `any`

``` swift
case any(of: [DereferencedJSONSchema], discriminator: OpenAPI.Discriminator?)
```

### `not`

``` swift
case not(: DereferencedJSONSchema)
```

### `undefined`

This schema does not have a `type` specified. This is allowed
but does not offer much in the way of documenting the schema
so it is represented here as "undefined" with an optional
description.

``` swift
case undefined(description: String?)
```

## Properties

### `underlyingJSONSchema`

Get the JSONSchema representation of this
dereferenced schema.

``` swift
var underlyingJSONSchema: JSONSchema
```

It is always possible to represent a
`DereferencedJSONSchema` as a
`JSONSchema`, although the reverse is
not true.

### `required`

``` swift
var required: Bool
```

### `nullable`

``` swift
var nullable: Bool
```

### `title`

``` swift
var title: String?
```

### `description`

``` swift
var description: String?
```

### `discriminator`

``` swift
var discriminator: OpenAPI.Discriminator?
```

### `externalDocs`

``` swift
var externalDocs: OpenAPI.ExternalDocumentation?
```

### `allowedValues`

``` swift
var allowedValues: [AnyCodable]?
```

### `example`

``` swift
var example: AnyCodable?
```

### `readOnly`

``` swift
var readOnly: Bool
```

### `writeOnly`

``` swift
var writeOnly: Bool
```

### `deprecated`

``` swift
var deprecated: Bool
```

### `objectContext`

Get the context specific to an `object` schema. If not an
object schema, returns `nil`.

``` swift
var objectContext: ObjectContext?
```

### `arrayContext`

Get the context specific to an `array` schema. If not an
array schema, returns `nil`.

``` swift
var arrayContext: ArrayContext?
```
