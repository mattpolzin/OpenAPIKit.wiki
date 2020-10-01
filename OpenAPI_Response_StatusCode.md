# OpenAPI.Response.StatusCode

An HTTP Status code or status code range.

``` swift
public enum StatusCode
```

OpenAPI supports one of the following as a key in the [Responses Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#responses-object):

  - A `default` entry.

  - A specific status code.

  - A status code range.

The `.default` case is used for a default entry.

You can use integer literals to specify an exact status code.

Status code ranges are named in the `StatusCode.Range` enum. For example, the "1XX" range (100-199) can be written as either `.range(.information)` or as `.range(.init(rawValue: "1XX"))`.

## Inheritance

`Decodable`, `Encodable`, `Equatable`, `ExpressibleByIntegerLiteral`, `Hashable`, `RawRepresentable`

## Nested Type Aliases

### `RawValue`

``` swift
public typealias RawValue = String
```

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: String)
```

## Enumeration Cases

### `` `default` ``

``` swift
case `default`
```

### `range`

``` swift
case range(: Range)
```

### `status`

``` swift
case status(code: Int)
```

## Properties

### `rawValue`

``` swift
var rawValue: String
```

### `isSuccess`

``` swift
var isSuccess: Bool
```
