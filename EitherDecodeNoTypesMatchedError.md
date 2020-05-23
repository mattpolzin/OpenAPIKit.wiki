# EitherDecodeNoTypesMatchedError

``` swift
public struct EitherDecodeNoTypesMatchedError: Swift.Error, CustomDebugStringConvertible
```

## Inheritance

`CustomDebugStringConvertible`, `Swift.Error`

## Properties

### `codingPath`

``` swift
let codingPath: [CodingKey]
```

### `individualTypeFailures`

``` swift
let individualTypeFailures: [IndividualFailure]
```

### `debugDescription`

``` swift
var debugDescription: String
```

### `subjectName`

``` swift
var subjectName: String
```

### `codingPathWithoutSubject`

``` swift
var codingPathWithoutSubject: [CodingKey]
```

### `relativeCodingPathString`

``` swift
var relativeCodingPathString: String
```

### `errorCategory`

``` swift
var errorCategory: ErrorCategory
```
