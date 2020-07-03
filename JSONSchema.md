# JSONSchema

OpenAPI "Schema Object"

``` swift
public enum JSONSchema
```

See [OpenAPI Schema Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#schema-object).

## Inheritance

[`ComponentDictionaryLocatable`](./ComponentDictionaryLocatable), `Decodable`, `Encodable`, `Equatable`, [`JSONSchemaContext`](./JSONSchemaContext)

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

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
case one(of: [JSONSchema], discriminator: OpenAPI.Discriminator?)
```

### `any`

``` swift
case any(of: [JSONSchema], discriminator: OpenAPI.Discriminator?)
```

### `not`

``` swift
case not(: JSONSchema)
```

### `reference`

``` swift
case reference(: JSONReference<JSONSchema>)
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

### `openAPIComponentsKey`

``` swift
var openAPIComponentsKey: String
```

### `openAPIComponentsKeyPath`

``` swift
var openAPIComponentsKeyPath: KeyPath<OpenAPI.Components, OpenAPI.ComponentDictionary<Self>>
```

### `jsonTypeFormat`

The type and format of the schema.

``` swift
var jsonTypeFormat: JSONTypeFormat?
```

### `jsonType`

The fundamental type of the schema.

``` swift
var jsonType: JSONType?
```

> Important: "object," "array," "allOf,", "oneOf," "anyOf," "not," "reference," and "undefined" are not considered types and such schemas will return \`nil\` for this property.

### `required`

``` swift
var required: Bool
```

### `description`

``` swift
var description: String?
```

### `discriminator`

``` swift
var discriminator: OpenAPI.Discriminator?
```

### `nullable`

``` swift
var nullable: Bool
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

### `title`

``` swift
var title: String?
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

### `generalContext`

Get the general context most JSONSchemas have.

``` swift
var generalContext: JSONSchemaContext?
```

This is the information shared by most schemas.

Notably missing this general context are:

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

### `numberContext`

Get the context specific to a `number` schema. If not a
number schema, returns `nil`.

``` swift
var numberContext: NumericContext?
```

Although integers are numbers, an `integer` schema will
still return `nil` when asked for a `numberContext`.

If you wish to get a `NumericContext` from an `integer`
schema, take an `IntegerContext` and explicitly request
a `NumericContext` from it via its `numericContext`
accessor.

### `integerContext`

Get the context specific to an `integer` schema. If not an
integer schema, returns `nil`.

``` swift
var integerContext: IntegerContext?
```

### `stringContext`

Get the context specific to a `string` schema. If not a
string schema, returns `nil`.

``` swift
var stringContext: StringContext?
```

### `boolean`

A required, non-nullable boolean schema.

``` swift
var boolean: JSONSchema
```

### `string`

A required, non-nullable string schema.

``` swift
var string: JSONSchema
```

### `number`

A required, non-nullable number schema.

``` swift
var number: JSONSchema
```

### `integer`

A required, non-nullable integer schema.

``` swift
var integer: JSONSchema
```

### `object`

A required, non-nullable object schema.

``` swift
var object: JSONSchema
```

### `array`

A required, non-nullable array schema.

``` swift
var array: JSONSchema
```

## Methods

### `optionalSchemaObject()`

Return the optional version of this `JSONSchema`

``` swift
public func optionalSchemaObject() -> JSONSchema
```

### `requiredSchemaObject()`

Return the required version of this `JSONSchema`

``` swift
public func requiredSchemaObject() -> JSONSchema
```

### `nullableSchemaObject()`

Return the nullable version of this `JSONSchema`

``` swift
public func nullableSchemaObject() -> JSONSchema
```

### `with(allowedValues:)`

Return a version of this `JSONSchema` that only allows the given
values.

``` swift
public func with(allowedValues: [AnyCodable]) -> JSONSchema
```

### `with(example:)`

Returns a version of this `JSONSchema` that has the given example
attached.

``` swift
public func with(example: AnyCodable) throws -> JSONSchema
```

### `dereferencedSchemaObject()`

Returns a dereferenced schema object if this schema object
already does not contain any references.

``` swift
public func dereferencedSchemaObject() -> DereferencedJSONSchema?
```

To create a dereferenced schema object from a schema object
that does have references, use `dereferencedSchemaObject(resolvingIn:)`.

### `dereferencedSchemaObject(resolvingIn:)`

Returns a dereferenced schema object if all references in
this schema object can be found in the Components Object.

``` swift
public func dereferencedSchemaObject(resolvingIn components: OpenAPI.Components) throws -> DereferencedJSONSchema
```

> Important: Local dereferencing will \`throw\` if any \`JSONReferences\` point to other files or to locations within the same file other than the Components Object. It will also fail if any components are missing from the Components Object.

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

### `fragmentString(from:)`

Attempts to create a String from a JSON fragment (e.g. Bool, Double, String, etc.)

``` swift
internal static func fragmentString(from value: Any) -> String?
```

### `boolean(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:example:)`

Construct a boolean schema.

``` swift
public static func boolean(format: JSONTypeFormat.BooleanFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.BooleanFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `boolean(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:example:)`

Construct a boolean schema passing a variadic list of allowed values.

``` swift
public static func boolean(format: JSONTypeFormat.BooleanFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.BooleanFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `string(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minLength:maxLength:pattern:allowedValues:example:)`

Construct a string schema.

``` swift
public static func string(format: JSONTypeFormat.StringFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.StringFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minLength: Int = 0, maxLength: Int? = nil, pattern: String? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `string(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minLength:maxLength:pattern:allowedValues:example:)`

Construct a string schema passing a variadic list of allowed values.

``` swift
public static func string(format: JSONTypeFormat.StringFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.StringFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minLength: Int = 0, maxLength: Int? = nil, pattern: String? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `number(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

Construct a number schema.

``` swift
public static func number(format: JSONTypeFormat.NumberFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.NumberFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Double? = nil, maximum: (Double, exclusive: Bool)? = nil, minimum: (Double, exclusive: Bool)? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `number(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

Construct a number schema passing a variadic list of allowed values.

``` swift
public static func number(format: JSONTypeFormat.NumberFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.NumberFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Double? = nil, maximum: (Double, exclusive: Bool)? = nil, minimum: (Double, exclusive: Bool)? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `integer(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

Construct an integer schema.

``` swift
public static func integer(format: JSONTypeFormat.IntegerFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.IntegerFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Int? = nil, maximum: (Int, exclusive: Bool)? = nil, minimum: (Int, exclusive: Bool)? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `integer(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

Construct an integer schema passing a variadic list of allowed values.

``` swift
public static func integer(format: JSONTypeFormat.IntegerFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.IntegerFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Int? = nil, maximum: (Int, exclusive: Bool)? = nil, minimum: (Int, exclusive: Bool)? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `object(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minProperties:maxProperties:properties:additionalProperties:allowedValues:example:)`

Construct an objecy schema.

``` swift
public static func object(format: JSONTypeFormat.ObjectFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.ObjectFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minProperties: Int = 0, maxProperties: Int? = nil, properties: [String: JSONSchema] = [:], additionalProperties: Either<Bool, JSONSchema>? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `array(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minItems:maxItems:uniqueItems:items:allowedValues:example:)`

Construct an array schema.

``` swift
public static func array(format: JSONTypeFormat.ArrayFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.ArrayFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minItems: Int = 0, maxItems: Int? = nil, uniqueItems: Bool = false, items: JSONSchema? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `all(of:)`

Construct a schema stating all of the given fragment
requirements are met.

``` swift
public static func all(of schemas: [JSONSchemaFragment]) -> JSONSchema
```

### `all(of:discriminator:)`

Construct a schema stating all of the given fragment
requirements are met given a discriminator.

``` swift
public static func all(of schemas: JSONSchemaFragment, discriminator: OpenAPI.Discriminator? = nil) -> JSONSchema
```

### `one(of:)`

Construct a schema stating one of the given schema's
requirements are met.

``` swift
public static func one(of schemas: [JSONSchema]) -> JSONSchema
```

### `one(of:discriminator:)`

Construct a schema stating one of the given schema's
requirements are met given a discriminator.

``` swift
public static func one(of schemas: JSONSchema, discriminator: OpenAPI.Discriminator? = nil) -> JSONSchema
```

### `any(of:)`

Construct a schema stating any of the given schema's
requirements are met.

``` swift
public static func any(of schemas: [JSONSchema]) -> JSONSchema
```

### `any(of:discriminator:)`

Construct a schema stating any of the given schema's
requirements are met given a discriminator.

``` swift
public static func any(of schemas: JSONSchema, discriminator: OpenAPI.Discriminator? = nil) -> JSONSchema
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
