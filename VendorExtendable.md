# VendorExtendable

A `VendorExtendable` type is a type that supports arbitrary
additions as long as those additions are keyed by strings starting
with "x-" (e.g. "x-customThing").

``` swift
public protocol VendorExtendable 
```

## Requirements

### VendorExtensions

``` swift
typealias VendorExtensions = [String: AnyCodable]
```

### vendorExtensions

Dictionary of vendor extensions.

``` swift
var vendorExtensions: VendorExtensions 
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.
