# OpenAPI.Components.ReferenceError

``` swift
public enum ReferenceError
```

## Inheritance

`CustomStringConvertible`, `Equatable`, `Swift.Error`

## Enumeration Cases

### `cannotLookupRemoteReference`

``` swift
case cannotLookupRemoteReference
```

### `missingOnCreation`

``` swift
case missingOnCreation(name: String, key: String)
```

### `missingOnLookup`

``` swift
case missingOnLookup(name: String, key: String)
```

## Properties

### `description`

``` swift
var description: String
```
