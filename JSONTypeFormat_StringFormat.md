# JSONTypeFormat.StringFormat

The allowed "format" properties for `.string` schemas.

``` swift
public enum StringFormat: RawRepresentable, Equatable, OpenAPIFormat 
```

## Inheritance

`Equatable`, [`OpenAPIFormat`](./OpenAPIFormat), `RawRepresentable`

## Nested Type Aliases

### `SwiftType`

``` swift
public typealias SwiftType = String
```

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue: String) 
```

## Enumeration Cases

### `generic`

``` swift
case generic
```

### `byte`

``` swift
case byte
```

### `binary`

``` swift
case binary
```

### `date`

``` swift
case date
```

### `dateTime`

A string instance is valid against this attribute if it is a valid
date representation as defined by
https:​//tools.ietf.org/html/rfc3339\#section-5.6

``` swift
case dateTime
```

### `password`

``` swift
case password
```

### `other`

``` swift
case other(String)
```

## Properties

### `rawValue`

``` swift
public var rawValue: String 
```

### `unspecified`

``` swift
public static var unspecified: StringFormat 
```

### `jsonType`

``` swift
public var jsonType: JSONType 
```

## Methods

### `extended(_:)`

``` swift
public static func extended(_ format: Extended) -> Self 
```
