# DereferencedOperation.ResponseOutcome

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
public init(
            status: OpenAPI.Response.StatusCode,
            response: DereferencedResponse
        ) 
```

## Properties

### `status`

``` swift
public let status: OpenAPI.Response.StatusCode
```

### `response`

``` swift
public let response: DereferencedResponse
```
