# EitherDecodeNoTypesMatchedError.IndividualFailure

``` swift
public struct IndividualFailure: Swift.Error
```

## Inheritance

`Swift.Error`

## Properties

### `type`

``` swift
let type: Any.Type
```

### `error`

``` swift
let error: DecodingError
```

### `typeString`

``` swift
var typeString: String
```

### `fullCodingPath`

This retrieves the coding path of any underlying error
which will be at least as long if not longer than that of
the `IndividualFailure`

``` swift
var fullCodingPath: [CodingKey]
```

## Methods

### `codingPath(relativeTo:)`

``` swift
func codingPath(relativeTo other: [CodingKey]) -> [CodingKey]
```
