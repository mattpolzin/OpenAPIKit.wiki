# OpenAPIFormat

OpenAPI formats represent the valid formats a
raw type can take on to better specify its allowed
values and intended semantics.

``` swift
public protocol OpenAPIFormat: SwiftTyped, Codable, Equatable, RawRepresentable, Validatable where RawValue == String 
```

For example, a `string` might have the `date-time` format, indicating
it is representative of a date/time and also indicating its format
adheres to the [RFC3339](https://xml2rfc.ietf.org/public/rfc/html/rfc3339.html#anchor14)
specification for a "date-time."

See "formats" under the OpenAPI [data type](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#data-types)
documentation.

## Inheritance

`Codable`, `Equatable`, `RawRepresentable`, [`SwiftTyped`](./SwiftTyped), [`Validatable`](./Validatable)

## Requirements

### unspecified

``` swift
static var unspecified: Self 
```

### jsonType

``` swift
var jsonType: JSONType 
```
