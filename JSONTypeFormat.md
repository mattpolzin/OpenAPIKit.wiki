# JSONTypeFormat

``` swift
public enum JSONTypeFormat
```

## Inheritance

`Equatable`

## Enumeration Cases

### `boolean`

``` swift
case boolean(: BooleanFormat)
```

### `object`

``` swift
case object(: ObjectFormat)
```

### `array`

``` swift
case array(: ArrayFormat)
```

### `number`

``` swift
case number(: NumberFormat)
```

### `integer`

``` swift
case integer(: IntegerFormat)
```

### `string`

``` swift
case string(: StringFormat)
```

## Properties

### `jsonType`

``` swift
var jsonType: JSONType
```

### `swiftType`

``` swift
var swiftType: Any.Type
```
