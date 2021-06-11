# JSONTypeFormat

The combination of a JSON Schema type and format.

``` swift
public enum JSONTypeFormat: Equatable 
```

See the `JSONType` and `OpenAPIFormat`
types for more information on each.

You can also find information on types and
formats in the OpenAPI Specification's
section on [data types](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#data-types).

## Inheritance

`Equatable`

## Enumeration Cases

### `boolean`

``` swift
case boolean(BooleanFormat)
```

### `object`

``` swift
case object(ObjectFormat)
```

### `array`

``` swift
case array(ArrayFormat)
```

### `number`

``` swift
case number(NumberFormat)
```

### `integer`

``` swift
case integer(IntegerFormat)
```

### `string`

``` swift
case string(StringFormat)
```

## Properties

### `jsonType`

``` swift
public var jsonType: JSONType 
```

### `swiftType`

``` swift
public var swiftType: Any.Type 
```
