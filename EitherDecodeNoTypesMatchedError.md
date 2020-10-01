# EitherDecodeNoTypesMatchedError

``` swift
public struct EitherDecodeNoTypesMatchedError: Swift.Error, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, `Swift.Error`

## Properties

### `codingPath`

``` swift
let codingPath: [CodingKey]
```

### `individualTypeFailures`

``` swift
let individualTypeFailures: [IndividualFailure]
```

### `description`

``` swift
var description: String
```
