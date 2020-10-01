# OpenAPI.Error.Decoding.Path.Context

``` swift
public enum Context
```

## Enumeration Cases

### `endpoint`

``` swift
case endpoint(: Operation)
```

### `inconsistency`

``` swift
case inconsistency(: InconsistencyError)
```

### `other`

``` swift
case other(: Swift.DecodingError)
```

### `neither`

``` swift
case neither(: EitherDecodeNoTypesMatchedError)
```
