# OpenAPI.OAuthFlows.ClientCredentials

``` swift
@dynamicMemberLookup public struct ClientCredentials: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(tokenUrl:refreshUrl:scopes:)`

``` swift
public init(tokenUrl: URL, refreshUrl: URL? = nil, scopes: OrderedDictionary<Scope, ScopeDescription>)
```

## Properties

### `common`

``` swift
let common: CommonFields
```

### `tokenUrl`

``` swift
let tokenUrl: URL
```
