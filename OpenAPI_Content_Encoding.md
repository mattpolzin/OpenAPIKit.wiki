# OpenAPI.Content.Encoding

OpenAPI Spec "Encoding Object"

``` swift
public struct Encoding: Equatable
```

See [OpenAPI Encoding Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#encoding-object).

## Inheritance

`Decodable`, `Encodable`, `Equatable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

## Nested Type Aliases

### `Style`

``` swift
public typealias Style = OpenAPI.Parameter.SchemaContext.Style
```

## Initializers

### `init(contentType:headers:style:allowReserved:)`

``` swift
public init(contentType: OpenAPI.ContentType? = nil, headers: OpenAPI.Header.Map? = nil, style: Style = Self.defaultStyle, allowReserved: Bool = false)
```

### `init(contentType:headers:style:explode:allowReserved:)`

``` swift
public init(contentType: OpenAPI.ContentType? = nil, headers: OpenAPI.Header.Map? = nil, style: Style = Self.defaultStyle, explode: Bool, allowReserved: Bool = false)
```

## Properties

### `contentType`

``` swift
let contentType: OpenAPI.ContentType?
```

### `headers`

``` swift
let headers: OpenAPI.Header.Map?
```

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

### `defaultStyle`

``` swift
let defaultStyle: Style
```
