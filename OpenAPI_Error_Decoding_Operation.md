# OpenAPI.Error.Decoding.Operation

``` swift
public struct Operation: OpenAPIError
```

## Inheritance

[`DiggingError`](./DiggingError), [`OpenAPIError`](./OpenAPIError)

## Properties

### `endpoint`

``` swift
let endpoint: OpenAPI.HttpMethod
```

### `context`

``` swift
let context: Context
```

### `relativeCodingPath`

``` swift
let relativeCodingPath: [CodingKey]
```
