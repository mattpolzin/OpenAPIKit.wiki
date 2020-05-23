# JSONSchemaContext

A schema context stores information about a schema.
All schemas can have the contextual information in
this protocol.

``` swift
public protocol JSONSchemaContext
```

## Requirements

## required

``` swift
var required: Bool
```

## nullable

``` swift
var nullable: Bool
```

## title

``` swift
var title: String?
```

## description

``` swift
var description: String?
```

## discriminator

``` swift
var discriminator: OpenAPI.Discriminator?
```

## externalDocs

``` swift
var externalDocs: OpenAPI.ExternalDocumentation?
```

## allowedValues

``` swift
var allowedValues: [AnyCodable]?
```

## example

``` swift
var example: AnyCodable?
```

## readOnly

``` swift
var readOnly: Bool
```

## writeOnly

``` swift
var writeOnly: Bool
```

## deprecated

``` swift
var deprecated: Bool
```
