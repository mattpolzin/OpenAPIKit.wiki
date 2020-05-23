# JSONSchemaFragment.StringContext

``` swift
public struct StringContext: Equatable
```

## Inheritance

`Decodable`, `Equatable`

## Initializers

### `init(maxLength:minLength:pattern:)`

``` swift
public init(maxLength: Int? = nil, minLength: Int? = nil, pattern: String? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `maxLength`

``` swift
var maxLength: Int?
```

### `minLength`

``` swift
var minLength: Int?
```

### `pattern`

``` swift
var pattern: String?
```
