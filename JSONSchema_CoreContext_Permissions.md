# JSONSchema.CoreContext.Permissions

``` swift
public enum Permissions: String, Codable 
```

## Inheritance

`Codable`, `String`

## Initializers

### `init(_:)`

``` swift
public init<Format: OpenAPIFormat>(
                _ permissions: CoreContext<Format>.Permissions
            ) 
```

## Enumeration Cases

### `readOnly`

``` swift
case readOnly
```

### `writeOnly`

``` swift
case writeOnly
```

### `readWrite`

``` swift
case readWrite
```
