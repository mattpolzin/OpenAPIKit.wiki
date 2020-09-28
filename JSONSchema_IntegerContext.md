# JSONSchema.IntegerContext

The context that only applies to `.integer` schemas.

``` swift
public struct IntegerContext: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(multipleOf:maximum:minimum:)`

``` swift
public init(multipleOf: Int? = nil, maximum: (Int, exclusive: Bool)? = nil, minimum: (Int, exclusive: Bool)? = nil)
```

### `init?(from:)`

Create an `IntegerContext` from the given `NumericContext`.

``` swift
public init?(from numericContext: NumericContext)
```

This will only succeed if all properties of the `NumericContext` are
integers.

### `init(multipleOf:maximum:minimum:)`

``` swift
internal init(multipleOf: Int?, maximum: Bound?, minimum: Bound?)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `multipleOf`

A numeric instance is valid only if division by this keyword's value results in an integer. Defaults to nil.

``` swift
let multipleOf: Int?
```

### `maximum`

``` swift
let maximum: Bound?
```

### `minimum`

``` swift
let minimum: Bound?
```

### `numericContext`

Get the `NumericContext` that describes this
`IntegerContext`.

``` swift
var numericContext: NumericContext
```

## Methods

### `combined(with:)`

``` swift
internal func combined(with other: JSONSchema.IntegerContext) throws -> JSONSchema.IntegerContext
```

### `validatedContext()`

``` swift
internal func validatedContext() throws -> JSONSchema.IntegerContext
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
