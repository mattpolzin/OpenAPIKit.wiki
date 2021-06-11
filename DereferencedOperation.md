# DereferencedOperation

An `OpenAPI.Operation` type that guarantees
its `parameters`, `requestBody`, `responses`,
and `security` are inlined instead of referenced.

``` swift
@dynamicMemberLookup
public struct DereferencedOperation: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `underlyingOperation`

The original `OpenAPI.Operation` prior to being dereferenced.

``` swift
public let underlyingOperation: OpenAPI.Operation
```

### `parameters`

A dereferenced array of parameters.

``` swift
public let parameters: [DereferencedParameter]
```

### `requestBody`

A dereferenced request body.

``` swift
public let requestBody: DereferencedRequest?
```

### `responses`

A dereferenced map of responses.

``` swift
public let responses: DereferencedResponse.Map
```

### `security`

An array of dereferenced security requirements.

``` swift
public let security: [DereferencedSecurityRequirement]?
```

If defined, overrides the security requirements in the
root document `security` array.

Each secutity requirement in this array is an alternative, only
one of which must be met for the request to be authorized.

By contrast, all entries in an individual `DereferencedSecurityRequirement`
(which is itself a dictionary) must be met.

`nil` indicates this operation uses the security requirements
defined at the root of the document.

### `responseOutcomes`

Get all response outcomes for this operation.

``` swift
public var responseOutcomes: [ResponseOutcome] 
```

#### Returns

An array of `ResponseOutcomes` with the status and the response for the status.
