# JSONSchemaFragment.GeneralContext

``` swift
public struct GeneralContext: Equatable
```

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(format:description:title:nullable:deprecated:externalDocs:allowedValues:example:readOnly:writeOnly:)`

``` swift
public init(format: String? = nil, description: String? = nil, title: String? = nil, nullable: Bool? = nil, deprecated: Bool? = nil, externalDocs: OpenAPI.ExternalDocumentation? = nil, allowedValues: [AnyCodable]? = nil, example: AnyCodable? = nil, readOnly: Bool? = nil, writeOnly: Bool? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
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
