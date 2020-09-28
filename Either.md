# Either

Can contain a value of either type `A` or type `B`.

``` swift
public enum Either<A, B>
```

If it contains a value of type `A`, then the value can
be accessed with the `.a` property and similarly for
type `B` and the `.b` property.

A type-erased value can be retrieved with the `.value`
property.

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Decodable`, `Encodable`, [`LocallyDereferenceable`](./LocallyDereferenceable)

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

### `debugDescription`

``` swift
var debugDescription: String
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
