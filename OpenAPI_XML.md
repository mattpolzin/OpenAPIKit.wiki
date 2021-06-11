# OpenAPI.XML

OpenAPI Spec "XML Object"

``` swift
public struct XML: Equatable 
```

See [OpenAPI XML Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#xml-object).

## Inheritance

`Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(name:namespace:prefix:attribute:wrapped:)`

``` swift
public init(
            name: String? = nil,
            namespace: URL? = nil,
            prefix: String? = nil,
            attribute: Bool = false,
            wrapped: Bool = false
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `name`

``` swift
public let name: String?
```

### `namespace`

``` swift
public let namespace: URL?
```

### `prefix`

``` swift
public let prefix: String?
```

### `attribute`

``` swift
public let attribute: Bool 
```

### `wrapped`

``` swift
public let wrapped: Bool 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
