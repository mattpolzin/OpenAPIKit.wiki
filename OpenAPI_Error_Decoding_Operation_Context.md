# OpenAPI.Error.Decoding.Operation.Context

``` swift
public enum Context
```

## Enumeration Cases

### `request`

``` swift
case request(: Request)
```

### `response`

``` swift
case response(: Response)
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
