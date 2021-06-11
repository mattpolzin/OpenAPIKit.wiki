# JSONType

The raw types supported by JSON Schema.

``` swift
public enum JSONType: String, Codable 
```

These are the OpenAPI [data types](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#data-types)
and additionally the `object` and `array`
"compound" data types.

  - boolean

  - object

  - array

  - number

  - integer

  - string

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `boolean`

``` swift
case boolean = "boolean"
```

### `object`

``` swift
case object = "object"
```

### `array`

``` swift
case array = "array"
```

### `number`

``` swift
case number = "number"
```

### `integer`

``` swift
case integer = "integer"
```

### `string`

``` swift
case string = "string"
```
