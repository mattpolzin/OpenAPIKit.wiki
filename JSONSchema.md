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

``` swift
var jsonTypeFormat: JSONTypeFormat?
```

### `required`

`true` if values for this schema are required, `false` if they
are optional (and can therefore be omitted from request/response data).

``` swift
var required: Bool
```

> Important: \*\*Nullability:\*\* Whether or not a value can be  \`null\`.
>   
> \*\*Optionality:\*\* Whether or not a key/value can be entirely
> omitted from request/response data.
>   

### `description`

Get the description, if specified. If unspecified, returns `nil`.

``` swift
var description: String?
```

### `discriminator`

Get the discriminator, if specified. If unspecified, returns `nil`.

``` swift
var discriminator: OpenAPI.Discriminator?
```

### `nullable`

`true` if values for this schema can be `null`.

``` swift
var nullable: Bool
```

> Important: \*\*Nullability:\*\* Whether or not a value can be  \`null\`.
>   
> \*\*Optionality:\*\* Whether or not a key/value can be entirely
> omitted from request/response data.
>   

### `readOnly`

`true` if this schema can only be read from and is therefore
unsupported for request data.

``` swift
var readOnly: Bool
```

### `writeOnly`

`true` if this schema can only be written to and is therefore
unavailable in response data.

``` swift
var writeOnly: Bool
```

### `deprecated`

`true` if this schema is deprecated, `false` otherwise.

``` swift
var deprecated: Bool
```

### `title`

Get the title, if specified. If unspecified, returns `nil`.

``` swift
var title: String?
```

### `externalDocs`

Get the external docs, if specified. If unspecified, returns `nil`.

``` swift
var externalDocs: OpenAPI.ExternalDocumentation?
```

### `allowedValues`

Get the allowed values, if specified. If unspecified, returns `nil`.

``` swift
var allowedValues: [AnyCodable]?
```

### `example`

Get an example, if specified. If unspecified, returns `nil`.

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

``` swift
var boolean: JSONSchema
```

### `string`

``` swift
var string: JSONSchema
```

### `number`

``` swift
var number: JSONSchema
```

### `integer`

``` swift
var integer: JSONSchema
```

### `object`

``` swift
var object: JSONSchema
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

### `fragmentString(from:)`

Attempts to create a String from a JSON fragment (e.g. Bool, Double, String, etc.)

``` swift
internal static func fragmentString(from value: Any) -> String?
```

### `boolean(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:example:)`

``` swift
public static func boolean(format: JSONTypeFormat.BooleanFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.BooleanFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `boolean(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:allowedValues:example:)`

``` swift
public static func boolean(format: JSONTypeFormat.BooleanFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.BooleanFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `string(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minLength:maxLength:pattern:allowedValues:example:)`

``` swift
public static func string(format: JSONTypeFormat.StringFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.StringFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minLength: Int = 0, maxLength: Int? = nil, pattern: String? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `string(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minLength:maxLength:pattern:allowedValues:example:)`

``` swift
public static func string(format: JSONTypeFormat.StringFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.StringFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minLength: Int = 0, maxLength: Int? = nil, pattern: String? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `number(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

``` swift
public static func number(format: JSONTypeFormat.NumberFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.NumberFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Double? = nil, maximum: (Double, exclusive: Bool)? = nil, minimum: (Double, exclusive: Bool)? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `number(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

``` swift
public static func number(format: JSONTypeFormat.NumberFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.NumberFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Double? = nil, maximum: (Double, exclusive: Bool)? = nil, minimum: (Double, exclusive: Bool)? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `integer(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

``` swift
public static func integer(format: JSONTypeFormat.IntegerFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.IntegerFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Int? = nil, maximum: (Int, exclusive: Bool)? = nil, minimum: (Int, exclusive: Bool)? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `integer(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:multipleOf:maximum:minimum:allowedValues:example:)`

``` swift
public static func integer(format: JSONTypeFormat.IntegerFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.IntegerFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, multipleOf: Int? = nil, maximum: (Int, exclusive: Bool)? = nil, minimum: (Int, exclusive: Bool)? = nil, allowedValues: AnyCodable, example: AnyCodable? = nil) -> JSONSchema
```

### `object(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minProperties:maxProperties:properties:additionalProperties:allowedValues:example:)`

``` swift
public static func object(format: JSONTypeFormat.ObjectFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.ObjectFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minProperties: Int = 0, maxProperties: Int? = nil, properties: [String: JSONSchema] = [:], additionalProperties: Either<Bool, JSONSchema>? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `array(format:required:nullable:permissions:deprecated:title:description:discriminator:externalDocs:minItems:maxItems:uniqueItems:items:allowedValues:example:)`

``` swift
public static func array(format: JSONTypeFormat.ArrayFormat = .unspecified, required: Bool = true, nullable: Bool = false, permissions: JSONSchema.Context<JSONTypeFormat.ArrayFormat>.Permissions = .readWrite, deprecated: Bool = false, title: String? = nil, description: String? = nil, discriminator: OpenAPI.Discriminator? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, minItems: Int = 0, maxItems: Int? = nil, uniqueItems: Bool = false, items: JSONSchema? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil) -> JSONSchema
```

### `all(of:)`

``` swift
public static func all(of schemas: [JSONSchemaFragment]) -> JSONSchema
```

### `all(of:discriminator:)`

``` swift
public static func all(of schemas: JSONSchemaFragment, discriminator: OpenAPI.Discriminator? = nil) -> JSONSchema
```

### `one(of:)`

``` swift
public static func one(of schemas: [JSONSchema]) -> JSONSchema
```

### `one(of:discriminator:)`

``` swift
public static func one(of schemas: JSONSchema, discriminator: OpenAPI.Discriminator? = nil) -> JSONSchema
```

### `any(of:)`

``` swift
public static func any(of schemas: [JSONSchema]) -> JSONSchema
```

### `any(of:discriminator:)`

``` swift
public static func any(of schemas: JSONSchema, discriminator: OpenAPI.Discriminator? = nil) -> JSONSchema
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
