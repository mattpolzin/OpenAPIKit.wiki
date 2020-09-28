# JSONSchema.NumericContext

The context that only applies to `.number` schemas.

``` swift
public struct NumericContext: Equatable
```

> Note: Although integers are numbers, \`integer\` schemas have their own context type. An \`IntegerContext\` \*can\* be asked for the \`NumericContext\` that would describe it via its \`numericContext\` property.

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(multipleOf:maximum:minimum:)`

``` swift
public init(multipleOf: Double? = nil, maximum: (Double, exclusive: Bool)? = nil, minimum: (Double, exclusive: Bool)? = nil)
```

### `init(multipleOf:maximum:minimum:)`

``` swift
internal init(multipleOf: Double?, maximum: Bound?, minimum: Bound?)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `multipleOf`

A numeric instance is valid only if division by this keyword's value results in an integer. Defaults to nil.

``` swift
let multipleOf: Double?
```

### `maximum`

``` swift
let maximum: Bound?
```

### `minimum`

``` swift
let minimum: Bound?
```

## Methods

### `combined(with:)`

``` swift
internal func combined(with other: JSONSchema.NumericContext) throws -> JSONSchema.NumericContext
```

### `validatedContext()`

``` swift
internal func validatedContext() throws -> JSONSchema.NumericContext
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
