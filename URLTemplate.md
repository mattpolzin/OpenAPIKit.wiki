# URLTemplate

A URL that may contain variable placeholders.

``` swift
public struct URLTemplate: Hashable, RawRepresentable
```

Variable placeholders are enclosed with curly
braces. They can exist anywhere within the URL.

**Examples:**

``` 
// no variables
"https://website.com/a/path?query=value"

// scheme
"{scheme}://website.com/a/path?query=value"

// host
"https://{host}/a/path?query=value"

// just the domain
"https://{domain}.com/a/path?query=value"

// the whole url
"{server}"

// etc.
```

## Inheritance

`Decodable`, `Encodable`, `Hashable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

Create a URLTemplate from the string if possible.

``` swift
public init?(rawValue: String)
```

A non-throwing version of `init(templateString:)`.

### `init(templateString:)`

Create a URLTemplate from the string if possible.

``` swift
public init(templateString: String) throws
```

A throwing version of `init?(rawValue:)`.

### `init(url:)`

Create a constant (no variables) URLTemplate from the given URL.

``` swift
public init(url: URL)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `rawValue`

The string value of the URL.

``` swift
let rawValue: String
```

This is equivalent to the `absoluteString`
(i.e. the entire URL).

### `components`

The variable and constant components of teh URL.

``` swift
let components: [Component]
```

Variables are enclosed in curly braces (`{variable}`)
and everything between variables is "constant."

In the URL `{scheme}://website.com/{path}`
there are two variables (`scheme` and `path`) separated
by the "://website.com/" portion which is a constant.

### `absoluteString`

The entire URL as a string.

``` swift
var absoluteString: String
```

This is equivalent to the `absoluteString` provided
by the Foundation `URL` type except that a
`URLTemplate`'s `absoluteString` can contain
variable placeholders.

### `url`

Get a URL from this templated URL if it is a valid URL already.

``` swift
var url: URL?
```

Templated URLs with variables in them will not be valid URLs
and are therefore guaranteed to return `nil`.

### `variables`

Get the names of all variables in the URL Template.

``` swift
var variables: [String]
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
