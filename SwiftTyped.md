# SwiftTyped

An OpenAPI type with an associated value representing its Swift type.

``` swift
public protocol SwiftTyped 
```

For example, `JSONTypeFormat.BooleanFormat` is associated with
the `Bool` Swift type.

## Requirements

### SwiftType

``` swift
associatedtype SwiftType: Codable, Equatable
```
