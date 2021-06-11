# OpenAPI.Document.Version

The OpenAPI Specification version.

``` swift
public enum Version: String, Codable 
```

OpenAPIKit only explicitly supports versions that can be found in
this enum. Other versions may or may not be decodable by
OpenAPIKit to a certain extent.

## Inheritance

`Codable`, `String`

## Enumeration Cases

### `v3_0_0`

``` swift
case v3_0_0 = "3.0.0"
```

### `v3_0_1`

``` swift
case v3_0_1 = "3.0.1"
```

### `v3_0_2`

``` swift
case v3_0_2 = "3.0.2"
```

### `v3_0_3`

``` swift
case v3_0_3 = "3.0.3"
```
