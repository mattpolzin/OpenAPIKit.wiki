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

## Initializers

### `init(_:resolvingIn:)`

Create a `DereferencedSecurityRequirement` if all references in the
security requirement can be found in the given Components Object.

``` swift
public init(_ securityRequirement: OpenAPI.SecurityRequirement, resolvingIn components: OpenAPI.Components) throws
```

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

## Properties

### `underlyingSecurityRequirement`

The `OpenAPI.SecurityRequirement` representation of this
`DereferencedSecurityRequirement`.

``` swift
let underlyingSecurityRequirement: OpenAPI.SecurityRequirement
```

### `schemes`

A dictionary mapping security scheme names to the schemes themselves
and (when relevant) the security scopes required on the given schemes.

``` swift
let schemes: [String: ScopedScheme]
```
