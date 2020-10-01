# OpenAPI.Parameter.SchemaContext

OpenAPI Spec "Parameter Object" schema and style configuration.

``` swift
public struct SchemaContext: Equatable
```

See [OpenAPI Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#parameter-object)
and [OpenAPI Style Values](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#style-values).

## Inheritance

`Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Initializers

### `init(_:style:explode:allowReserved:example:)`

``` swift
public init(_ schema: JSONSchema, style: Style, explode: Bool, allowReserved: Bool = false, example: AnyCodable? = nil)
```

### `init(_:style:allowReserved:example:)`

``` swift
public init(_ schema: JSONSchema, style: Style, allowReserved: Bool = false, example: AnyCodable? = nil)
```

### `init(schemaReference:style:explode:allowReserved:example:)`

``` swift
public init(schemaReference: JSONReference<JSONSchema>, style: Style, explode: Bool, allowReserved: Bool = false, example: AnyCodable? = nil)
```

### `init(schemaReference:style:allowReserved:example:)`

``` swift
public init(schemaReference: JSONReference<JSONSchema>, style: Style, allowReserved: Bool = false, example: AnyCodable? = nil)
```

### `init(_:style:explode:allowReserved:examples:)`

``` swift
public init(_ schema: JSONSchema, style: Style, explode: Bool, allowReserved: Bool = false, examples: OpenAPI.Example.Map?)
```

### `init(_:style:allowReserved:examples:)`

``` swift
public init(_ schema: JSONSchema, style: Style, allowReserved: Bool = false, examples: OpenAPI.Example.Map?)
```

### `init(schemaReference:style:explode:allowReserved:examples:)`

``` swift
public init(schemaReference: JSONReference<JSONSchema>, style: Style, explode: Bool, allowReserved: Bool = false, examples: OpenAPI.Example.Map?)
```

### `init(schemaReference:style:allowReserved:examples:)`

``` swift
public init(schemaReference: JSONReference<JSONSchema>, style: Style, allowReserved: Bool = false, examples: OpenAPI.Example.Map?)
```

## Properties

### `style`

``` swift
let style: Style
```

### `explode`

``` swift
let explode: Bool
```

### `allowReserved`

``` swift
let allowReserved: Bool
```

### `schema`

``` swift
let schema: Either<JSONReference<JSONSchema>, JSONSchema>
```

### `example`

``` swift
let example: AnyCodable?
```

### `examples`

``` swift
let examples: OpenAPI.Example.Map?
```
