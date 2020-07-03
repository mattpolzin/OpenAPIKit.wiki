# OpenAPI

The OpenAPI namespace

``` swift
public enum OpenAPI
```

## Nested Type Aliases

### `ComponentDictionary`

``` swift
public typealias ComponentDictionary<T> = OrderedDictionary<ComponentKey, T>
```

### `SecurityRequirement`

OpenAPI Spec "Security Requirement Object"

``` swift
public typealias SecurityRequirement = [JSONReference<SecurityScheme>: [String]]
```

If the security scheme is of type "oauth2" or "openIdConnect",
then the value is a list of scope names required for the execution.
For other security scheme types, the array MUST be empty.

Multiple entries in this dictionary indicate all schemes named are
required on the same request.

See [OpenAPI Security Requirement Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#security-requirement-object).
