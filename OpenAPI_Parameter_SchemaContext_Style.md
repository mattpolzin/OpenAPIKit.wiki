# OpenAPI.Parameter.SchemaContext.Style

``` swift
public enum Style
```

## Inheritance

`CaseIterable`, `Codable`, `String`

## Enumeration Cases

### `form`

``` swift
case form
```

### `simple`

``` swift
case simple
```

### `matrix`

``` swift
case matrix
```

### `label`

``` swift
case label
```

### `spaceDelimited`

``` swift
case spaceDelimited
```

### `pipeDelimited`

``` swift
case pipeDelimited
```

### `deepObject`

``` swift
case deepObject
```

## Properties

### `defaultExplode`

``` swift
var defaultExplode: Bool
```

## Methods

### `` `default`(for:) ``

Get the default `Style` for the given location
per the OpenAPI Specification.

``` swift
public static func `default`(for location: OpenAPI.Parameter.Context) -> Self
```

See the `style` fixed field under
[OpenAPI Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#parameter-object).
