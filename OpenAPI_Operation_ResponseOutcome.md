# OpenAPI.Operation.ResponseOutcome

A `ResponseOutcome` is the combination of a
status code and a response.

``` swift
public struct ResponseOutcome: Equatable
```

## Inheritance

`Equatable`

## Initializers

### `init(status:response:)`

``` swift
public init(status: OpenAPI.Response.StatusCode, response: Either<JSONReference<OpenAPI.Response>, OpenAPI.Response>)
```

## Properties

### `status`

``` swift
let status: OpenAPI.Response.StatusCode
```

### `response`

``` swift
let response: Either<JSONReference<OpenAPI.Response>, OpenAPI.Response>
```
