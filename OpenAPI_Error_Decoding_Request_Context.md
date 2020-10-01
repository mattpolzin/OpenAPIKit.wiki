# OpenAPI.Error.Decoding.Request.Context

``` swift
public enum Context
```

## Enumeration Cases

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
