# DereferencedPathItem.Endpoint

An `Endpoint` is the combination of an
HTTP method and an operation.

``` swift
public struct Endpoint: Equatable
```

## Inheritance

`Equatable`

## Properties

### `method`

``` swift
let method: OpenAPI.HttpMethod
```

### `operation`

``` swift
let operation: DereferencedOperation
```
