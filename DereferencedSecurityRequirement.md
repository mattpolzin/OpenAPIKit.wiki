# DereferencedSecurityRequirement

An `OpenAPI.SecurityRequirement` type that
contains the actual security schemas it would otherwise
just be referencing with the keys of the Security Requirement
dictionary.

``` swift
public struct DereferencedSecurityRequirement: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `underlyingSecurityRequirement`

The `OpenAPI.SecurityRequirement` representation of this
`DereferencedSecurityRequirement`.

``` swift
public let underlyingSecurityRequirement: OpenAPI.SecurityRequirement
```

### `schemes`

A dictionary mapping security scheme names to the schemes themselves
and (when relevant) the security scopes required on the given schemes.

``` swift
public let schemes: [String: ScopedScheme]
```
