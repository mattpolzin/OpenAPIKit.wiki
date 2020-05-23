# Either

``` swift
public enum Either<A, B>
```

## Inheritance

`CustomStringConvertible`, `Decodable`, `Encodable`

## Initializers

### `init(_:)`

``` swift
public init(_ a: A)
```

### `init(_:)`

``` swift
public init(_ b: B)
```

## Enumeration Cases

### `a`

``` swift
case a(: A)
```

### `b`

``` swift
case b(: B)
```

## Properties

### `description`

``` swift
var description: String
```

### `a`

``` swift
var a: A?
```

### `b`

``` swift
var b: B?
```

### `value`

``` swift
var value: Any
```
