# JSONTypeFormat.StringFormat.Extended

Popular non-standard "format" properties for `.string` schemas.

``` swift
public enum Extended: String, Equatable 
```

Specify with e.g. `.string(format: .extended(.uuid))`

## Inheritance

`Equatable`, `String`

## Enumeration Cases

### `uuid`

``` swift
case uuid = "uuid"
```

### `email`

``` swift
case email = "email"
```

### `hostname`

``` swift
case hostname = "hostname"
```

### `ipv4`

``` swift
case ipv4 = "ipv4"
```

### `ipv6`

``` swift
case ipv6 = "ipv6"
```

### `uri`

A string instance is valid against this attribute if it is a valid
URI, according to
https:​//tools.ietf.org/html/rfc3986

``` swift
case uri = "uri"
```

### `uriReference`

A string instance is valid against this attribute if it is a valid
URI, according to
https:​//tools.ietf.org/html/rfc3986

``` swift
case uriReference = "uriref"
```
