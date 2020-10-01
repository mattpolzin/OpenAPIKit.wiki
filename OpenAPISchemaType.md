# OpenAPISchemaType

Anything conforming to `OpenAPISchemaType` can provide an
OpenAPI schema representing itself.

``` swift
public protocol OpenAPISchemaType
```

## Requirements

### openAPISchema

The best `JSONSchema` representation for this type.

``` swift
var openAPISchema: JSONSchema
```
