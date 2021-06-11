# DereferencedDocument.Route

The pairing of a path and the path item that describes the
route at that path.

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
            pathItem: DereferencedPathItem
        ) 
```

## Properties

### `path`

``` swift
public let path: OpenAPI.Path
```

### `pathItem`

``` swift
public let pathItem: DereferencedPathItem
```
