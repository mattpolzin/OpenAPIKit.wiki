# OpenAPI.CallbackURL

A URL template where the placeholders are OpenAPI **Runtime Expressions** instead
of named variables.

``` swift
public struct CallbackURL: Hashable, RawRepresentable 
```

See [OpenAPI Callback Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#callback-object) and [OpenAPI Runtime Expression](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#runtime-expressions) for more.

## Inheritance

`Decodable`, `Encodable`, `Hashable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

Create a CallbackURL from the string if possible.

``` swift
public init?(rawValue: String) 
```

### `init(url:)`

``` swift
public init(url: URL) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `template`

``` swift
public let template: URLTemplate
```

### `rawValue`

The string value of the URL without variable replacement.

``` swift
public var rawValue: String 
```

Variables cannot be replaced based on other information in the
OpenAPI document; they are only available at "runtime" which is
where the name of the OpenAPI structure `CallbackURL`
represents comes from.

### `url`

Get a URL from the runtime expression if it is a valid URL without
variable replacement.

``` swift
public var url: URL? 
```

Callback URLs with variables in them will not be valid URLs
and are therefore guaranteed to return `nil`.

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
