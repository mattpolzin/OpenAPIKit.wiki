# ErrorCategory

``` swift
public enum ErrorCategory
```

## Enumeration Cases

### `typeMismatch`

The type with the given name was expected but not found.

``` swift
case typeMismatch(expectedTypeName: String)
```

### `typeMismatch2`

One of two possible types were expected but neither was found.

``` swift
case typeMismatch2(possibleTypeName1: String, possibleTypeName2: String, details: String)
```

### `missing`

Either a key or value was missing.

``` swift
case missing(: KeyValue)
```

### `dataCorrupted`

There was a data corruption issue (a bit of a catchall for errors not categorized otherwise).

``` swift
case dataCorrupted(underlying: Swift.Error?)
```

### `inconsistency`

Something inconsistent or disallowed according the OpenAPI Specification was found.

``` swift
case inconsistency(details: String)
```
