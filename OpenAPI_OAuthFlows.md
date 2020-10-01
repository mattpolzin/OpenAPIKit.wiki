# OpenAPI.OAuthFlows

OpenAPI Spec "Oauth Flows Object"

``` swift
public struct OAuthFlows: Equatable
```

See [OpenAPI Oauth Flows Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#oauth-flows-object).

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Nested Type Aliases

### `Scope`

``` swift
public typealias Scope = String
```

### `ScopeDescription`

``` swift
public typealias ScopeDescription = String
```

## Initializers

### `init(implicit:password:clientCredentials:authorizationCode:)`

``` swift
public init(implicit: Implicit? = nil, password: Password? = nil, clientCredentials: ClientCredentials? = nil, authorizationCode: AuthorizationCode? = nil)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `implicit`

``` swift
let implicit: Implicit?
```

### `password`

``` swift
let password: Password?
```

### `clientCredentials`

``` swift
let clientCredentials: ClientCredentials?
```

### `authorizationCode`

``` swift
let authorizationCode: AuthorizationCode?
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
