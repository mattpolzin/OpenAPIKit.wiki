# ComponentDictionaryLocatable

Anything conforming to ComponentDictionaryLocatable knows
where to find resources of its type in the Components Dictionary.

``` swift
public protocol ComponentDictionaryLocatable 
```

## Requirements

### openAPIComponentsKey

The JSON Reference path of this type.

``` swift
static var openAPIComponentsKey: String 
```

This can be used to create a JSON path
like `#/name1/name2/name3`

### openAPIComponentsKeyPath

``` swift
static var openAPIComponentsKeyPath: KeyPath<OpenAPI.Components, OpenAPI.ComponentDictionary<Self>> 
```
