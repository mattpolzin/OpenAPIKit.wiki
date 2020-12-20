# DereferencedJSONSchema

A `JSONSchema` type that guarantees none of its
nodes are references.

``` swift
@dynamicMemberLookup public enum DereferencedJSONSchema
```

## Inheritance

`Equatable`, [`JSONSchemaContext`](./JSONSchemaContext)

## Nested Type Aliases

### `CoreContext`

``` swift
public typealias CoreContext<Format: OpenAPIFormat> = JSONSchema.CoreContext<Format>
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

## Enumeration Cases

### `boolean`

``` swift
case boolean(: CoreContext<JSONTypeFormat.BooleanFormat>)
```

### `number`

``` swift
case number(: CoreContext<JSONTypeFormat.NumberFormat>, : NumericContext)
```

### `integer`

``` swift
case integer(: CoreContext<JSONTypeFormat.IntegerFormat>, : IntegerContext)
```

### `string`

``` swift
case string(: CoreContext<JSONTypeFormat.StringFormat>, : StringContext)
```

### `object`

``` swift
case object(: CoreContext<JSONTypeFormat.ObjectFormat>, : ObjectContext)
```

### `array`

``` swift
case array(: CoreContext<JSONTypeFormat.ArrayFormat>, : ArrayContext)
```

### `all`

``` swift
case all(of: [DereferencedJSONSchema], core: CoreContext<JSONTypeFormat.AnyFormat>)
```

### `one`

``` swift
case one(of: [DereferencedJSONSchema], core: CoreContext<JSONTypeFormat.AnyFormat>)
```

### `any`

``` swift
case any(of: [DereferencedJSONSchema], core: CoreContext<JSONTypeFormat.AnyFormat>)
```

### `not`

``` swift
case not(: DereferencedJSONSchema, core: CoreContext<JSONTypeFormat.AnyFormat>)
```

### `fragment`

Schemas without a `type`.

``` swift
case fragment(: CoreContext<JSONTypeFormat.AnyFormat>)
```

## Properties

### `jsonSchema`

Get the JSONSchema representation of this
dereferenced schema.

``` swift
var jsonSchema: JSONSchema
```

This will not necessarily be the same schema that
was used to create this dereferenced schema if
there was one.

It is always possible to represent a
`DereferencedJSONSchema` as a
`JSONSchema`, although the reverse is
not true.

### `formatString`

``` swift
var formatString: String?
```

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

### `defaultValue`

``` swift
var defaultValue: AnyCodable?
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

## Methods

### `simplified()`

Get a  simplified `DereferencedJSONSchema`.

``` swift
public func simplified() throws -> DereferencedJSONSchema
```

A fully simplified JSON Schema is both dereferenced and also
reduced to a more normal form where possible.

As an example, many compound schemas can be simplified.

``` 
{
    "allOf": [
        { "type": "object", "description": "Hello World" },
        {
            "properties": [
                "name": { "type": "string" }
            ]
        }
    ]
}

simplifies to ->

{
    "type": "object",
    "description": "Hello World",
    "properties": [
        "name": { "type": "string" }
    ]
}
```

You can create simplified schemas from the `DereferencedJSONSchema`
type with the `simplified()` method or you can create simplified schemas from
the `JSONSchema` type with the `simplified(given:)` method (which
combines dereferencing and resolving by taking the `OpenAPI.Components` as
input).
