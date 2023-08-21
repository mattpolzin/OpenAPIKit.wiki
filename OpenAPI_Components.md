# OpenAPI.Components

OpenAPI Spec "Components Object".

``` swift
public struct Components: Equatable, CodableVendorExtendable 
```

See [OpenAPI Components Object](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.3.md#components-object).

This is a place to put reusable components to
be referenced from other parts of the spec.

## Inheritance

[`CodableVendorExtendable`](./CodableVendorExtendable), `Decodable`, `Encodable`, `Equatable`

## Initializers

### `init(schemas:responses:parameters:examples:requestBodies:headers:securitySchemes:links:callbacks:vendorExtensions:)`

``` swift
public init(
            schemas: ComponentDictionary<JSONSchema> = [:],
            responses: ComponentDictionary<Response> = [:],
            parameters: ComponentDictionary<Parameter> = [:],
            examples: ComponentDictionary<Example> = [:],
            requestBodies: ComponentDictionary<Request> = [:],
            headers: ComponentDictionary<Header> = [:],
            securitySchemes: ComponentDictionary<SecurityScheme> = [:],
            links: ComponentDictionary<Link> = [:],
            callbacks: ComponentDictionary<Callbacks> = [:],
            vendorExtensions: [String: AnyCodable] = [:]
        ) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `schemas`

``` swift
public var schemas: ComponentDictionary<JSONSchema>
```

### `responses`

``` swift
public var responses: ComponentDictionary<Response>
```

### `parameters`

``` swift
public var parameters: ComponentDictionary<Parameter>
```

### `examples`

``` swift
public var examples: ComponentDictionary<Example>
```

### `requestBodies`

``` swift
public var requestBodies: ComponentDictionary<Request>
```

### `headers`

``` swift
public var headers: ComponentDictionary<Header>
```

### `securitySchemes`

``` swift
public var securitySchemes: ComponentDictionary<SecurityScheme>
```

### `callbacks`

``` swift
public var callbacks: ComponentDictionary<Callbacks>
```

### `links`

``` swift
public var links: ComponentDictionary<Link>
```

### `vendorExtensions`

Dictionary of vendor extensions.

``` swift
public var vendorExtensions: [String: AnyCodable]
```

These should be of the form:
`[ "x-extensionKey": <anything>]`
where the values are anything codable.

### `noComponents`

An empty OpenAPI Components Object.

``` swift
public static let noComponents: Components 
```

### `isEmpty`

``` swift
public var isEmpty: Bool 
```

### `componentNameExtension`

The extension name used to store a Components Object name (the key something is stored under
within the Components Object). This is used by OpenAPIKit to store the previous Component name
of an OpenAPI Object that has been dereferenced (pulled out of the Components and stored inline
in the OpenAPI Document).

``` swift
public static let componentNameExtension: String = "x-component-name"
```

## Methods

### `contains(_:)`

Check if the `Components` contains the given reference or not.

``` swift
public func contains<ReferenceType: Equatable & ComponentDictionaryLocatable>(_ reference: JSONReference<ReferenceType>) throws -> Bool 
```

Look up a reference in this components dictionary. If you want a
non-throwing alternative, you can pull a `JSONReference.InternalReference`
out of your `JSONReference` and pass that to `contains`
instead.

#### Throws

If the given reference cannot be checked against `Components` then this method will throw `ReferenceError`. This will occur when the given reference is a remote file reference.

### `contains(_:)`

Check if the `Components` contains the given internal reference or not.

``` swift
public func contains<ReferenceType: Equatable & ComponentDictionaryLocatable>(_ reference: JSONReference<ReferenceType>.InternalReference) -> Bool 
```

### `lookup(_:)`

Pass a reference to a component.
`lookup()` will return the component value if it is found
in the Components Object.

``` swift
public func lookup<ReferenceType: ComponentDictionaryLocatable>(_ reference: JSONReference<ReferenceType>) throws -> ReferenceType 
```

If you want to look something up without throwing, you might want to use the subscript
operator on the `Components`.

If you also want to fully dereference the value in question instead
of just looking it up see the various `dereference` functions
on this type for more information.

> 

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:​)` depending on whether the reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

### `lookup(_:)`

Pass an `Either` with a reference or a component.
`lookup()` will return the component value if it is found
in the Components Object.

``` swift
public func lookup<ReferenceType: ComponentDictionaryLocatable>(_ maybeReference: Either<JSONReference<ReferenceType>, ReferenceType>) throws -> ReferenceType 
```

If you want to look something up without throwing, you might want to use the subscript
operator on the `Components`.

If you also want to fully dereference the value in question instead
of just looking it up see the various `dereference` functions
on this type for more information.

> 

#### Throws

`ReferenceError.cannotLookupRemoteReference` or `MissingReferenceError.referenceMissingOnLookup(name:​)` depending on whether the reference points to another file or just points to a component in the same file that cannot be found in the Components Object.

### `reference(named:ofType:)`

Create a `JSONReference`.

``` swift
public func reference<ReferenceType: ComponentDictionaryLocatable & Equatable>(named name: String, ofType: ReferenceType.Type) throws -> JSONReference<ReferenceType> 
```

#### Throws

If the given name does not refer to an existing component of the given type.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
