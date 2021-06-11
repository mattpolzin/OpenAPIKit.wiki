# OpenAPI.Document.Route

A `Route` is the combination of a path (where the route lives)
and a path item (the definition of the route).

``` swift
public struct Route: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init(path:pathItem:)`

``` swift
public init(
            path: OpenAPI.Path,
            pathItem: OpenAPI.PathItem
        ) 
```

## Properties

### `path`

``` swift
public let path: OpenAPI.Path
```

### `pathItem`

``` swift
public let pathItem: OpenAPI.PathItem
```
