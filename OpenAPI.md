# OpenAPI

The OpenAPI namespace

``` swift
public enum OpenAPI 
```

## Nested Type Aliases

### `Callbacks`

A map from runtime expressions to path items to be used as
callbacks for the API.

``` swift
public typealias Callbacks = OrderedDictionary<CallbackURL, PathItem>
```

See [OpenAPI Callback Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#callback-object).

### `CallbacksMap`

A map of named collections of Callback Objects (`OpenAPI.Callbacks`).

``` swift
public typealias CallbacksMap = OrderedDictionary<String, Either<JSONReference<Callbacks>, Callbacks>>
```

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
