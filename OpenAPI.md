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

If the security scheme is of type "oauth2" or "openIdConnect",
then the value is a list of scope names required for the execution.
For other security scheme types, the array MUST be empty.

``` swift
public typealias SecurityRequirement = [JSONReference<SecurityScheme>: [String]]
```

OpenAPI Spec "Security Requirement Object"

See [OpenAPI Security Requirement Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#security-requirement-object).
