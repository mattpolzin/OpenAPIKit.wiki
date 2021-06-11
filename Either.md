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
case a(A)
```

### `b`

``` swift
case b(B)
```

## Properties

### `description`

``` swift
public var description: String 
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

### `a`

Get the first of the possible values of the `Either` (if it is
set).

``` swift
public var a: A? 
```

This is sometimes known as the `Left` or error case of some
`Either` types, but `OpenAPIKit` makes regular use of
this type in situations where neither of the possible values could
be considered an error. In fact, `OpenAPIKit` sticks to using
the Swift `Result` type where such semantics are needed.

### `b`

Get the second of the possible values of the `Either` (if
it is set).

``` swift
public var b: B? 
```

### `value`

``` swift
public var value: Any 
```
