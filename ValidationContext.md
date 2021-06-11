# ValidationContext

The context in which a validation can be applied.

``` swift
public struct ValidationContext<Subject: Validatable> 
```

It may or may not be important for a particular validation
to know what the whole `OpenAPI.Document` looks like
or the coding path where the validation is being applied,
but it always has access to these two pieces of information
in addition to the **subject** (a value of the type on which the
validation is specialized).

## Properties

### `document`

``` swift
public let document: OpenAPI.Document
```

### `subject`

``` swift
public let subject: Subject
```

### `codingPath`

``` swift
public let codingPath: [CodingKey]
```
