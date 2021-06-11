# OpenAPI.Components.ReferenceError

``` swift
public enum ReferenceError: Swift.Error, Equatable, CustomStringConvertible 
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
public var description: String 
```
