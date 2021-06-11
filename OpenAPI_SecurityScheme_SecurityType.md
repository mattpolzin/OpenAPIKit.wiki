# OpenAPI.SecurityScheme.SecurityType

``` swift
public enum SecurityType: Equatable 
```

## Inheritance

`Equatable`

## Enumeration Cases

### `apiKey`

``` swift
case apiKey(name: String, location: Location)
```

### `http`

``` swift
case http(scheme: String, bearerFormat: String?)
```

### `oauth2`

``` swift
case oauth2(flows: OAuthFlows)
```

### `openIdConnect`

``` swift
case openIdConnect(openIdConnectUrl: URL)
```

## Properties

### `name`

``` swift
public var name: Name 
```
