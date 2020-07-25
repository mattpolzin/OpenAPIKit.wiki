# JSONSchemaFragment

``` swift
public enum JSONSchemaFragment
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`, [`JSONSchemaFragmentContext`](./JSONSchemaFragmentContext)

## Nested Type Aliases

### `GeneralCodingKeys`

``` swift
private typealias GeneralCodingKeys = JSONSchema.ContextCodingKeys
```

### `IntegerCodingKeys`

``` swift
private typealias IntegerCodingKeys = JSONSchema.IntegerContext.CodingKeys
```

### `NumericCodingKeys`

``` swift
private typealias NumericCodingKeys = JSONSchema.NumericContext.CodingKeys
```

### `StringCodingKeys`

``` swift
private typealias StringCodingKeys = JSONSchema.StringContext.CodingKeys
```

### `ArrayCodingKeys`

``` swift
private typealias ArrayCodingKeys = JSONSchema.ArrayContext.CodingKeys
```

### `ObjectCodingKeys`

``` swift
private typealias ObjectCodingKeys = JSONSchema.ObjectContext.CodingKeys
```

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `general`

``` swift
case general(: GeneralContext)
```

### `boolean`

``` swift
case boolean(: GeneralContext)
```

### `integer`

``` swift
case integer(: GeneralContext, : IntegerContext)
```

### `number`

``` swift
case number(: GeneralContext, : NumericContext)
```

### `string`

``` swift
case string(: GeneralContext, : StringContext)
```

### `array`

``` swift
case array(: GeneralContext, : ArrayContext)
```

### `object`

``` swift
case object(: GeneralContext, : ObjectContext)
```

### `reference`

``` swift
case reference(: JSONReference<JSONSchema>)
```

## Properties

### `format`

``` swift
var format: String?
```

### `description`

``` swift
var description: String?
```

### `title`

``` swift
var title: String?
```

### `nullable`

``` swift
var nullable: Bool?
```

### `deprecated`

``` swift
var deprecated: Bool?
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
var readOnly: Bool?
```

### `writeOnly`

``` swift
var writeOnly: Bool?
```

## Methods

### `encodeGeneralProperties(for:to:)`

``` swift
private func encodeGeneralProperties(for type: JSONType?, to encoder: Encoder) throws
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
