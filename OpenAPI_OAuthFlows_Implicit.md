# OpenAPI.OAuthFlows.Implicit

``` swift
@dynamicMemberLookup public struct Implicit: Equatable
```

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(authorizationUrl:refreshUrl:scopes:)`

``` swift
public init(authorizationUrl: URL, refreshUrl: URL? = nil, scopes: OrderedDictionary<Scope, ScopeDescription>)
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
