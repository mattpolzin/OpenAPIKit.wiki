# JSONTypeFormat.StringFormat.Extended

Popular non-standard "format" properties for `.string` schemas.

``` swift
public enum Extended
```

Specify with e.g. `.string(format: .extended(.uuid))`

## Inheritance

`Equatable`, `String`

## Enumeration Cases

### `uuid`

``` swift
case uuid
```

### `email`

``` swift
case email
```

### `hostname`

``` swift
case hostname
```

### `ipv4`

``` swift
case ipv4
```

### `ipv6`

``` swift
case ipv6
```

### `uri`

A string instance is valid against this attribute if it is a valid
URI, according to
https:​//tools.ietf.org/html/rfc3986

``` swift
case uri
```

### `uriReference`

A string instance is valid against this attribute if it is a valid
URI, according to
https:​//tools.ietf.org/html/rfc3986

``` swift
case uriReference
```
