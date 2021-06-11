# URLTemplate.Component

URL Template components are either variables that can take on
different values depending on the context or they are constant
unchanging parts of the URL.

``` swift
public enum Component: Hashable, RawRepresentable 
```

## Inheritance

`Hashable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

Create a component from its raw value.

``` swift
public init?(rawValue: String) 
```

A constant's raw value is just the constant part of the URL.

A variable's raw value is the name of the variable enclosed in
curly braces.

## Enumeration Cases

### `variable`

``` swift
case variable(name: String)
```

### `constant`

``` swift
case constant(String)
```

## Properties

### `rawValue`

Get a component's raw value.

``` swift
public var rawValue: String 
```

A constant's raw value is just the constant part of the URL.

A variable's raw value is the name of the variable enclosed in
curly braces.

### `variableName`

Always `nil` for constants, but for variables, this will
return the variable name without the surrounding curly
braces that are just OpenAPI syntax. By contrast, the
`rawValue` of a variable *will* contain the curly braces.

``` swift
public var variableName: String? 
```
