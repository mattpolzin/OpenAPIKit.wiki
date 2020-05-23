# OpenAPI.OAuthFlows.AuthorizationCode

``` swift
@dynamicMemberLookup public struct AuthorizationCode: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(authorizationUrl:tokenUrl:refreshUrl:scopes:)`

``` swift
public init(authorizationUrl: URL, tokenUrl: URL, refreshUrl: URL? = nil, scopes: OrderedDictionary<Scope, ScopeDescription>)
```

## Properties

### `common`

``` swift
let common: CommonFields
```

### `authorizationUrl`

``` swift
let authorizationUrl: URL
```

### `tokenUrl`

``` swift
let tokenUrl: URL
```
