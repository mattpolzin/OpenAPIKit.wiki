# JSONReference

A JSON Reference which represents something like

``` swift
public enum JSONReference<ReferenceType: ComponentDictionaryLocatable>
```

``` 
$ref: filename.yml#/path/to/something
```

The filename is omitted for internal references and the path
is not required for external references.

The intention, as prescribed by the OpenAPI specification, is
for this type to conform to the logic in the
[JSON Reference spec](https://tools.ietf.org/html/draft-pbryan-zyp-json-ref-03).

## Inheritance

`Decodable`, `Encodable`, `Equatable`, `Hashable`, [`_OpenAPIReference`](./_OpenAPIReference)

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `` `internal` ``

The reference is internal to the file.

``` swift
case `internal`(: InternalReference)
```

### `external`

The reference refers to another file.

``` swift
case external(: URL)
```

## Properties

### `name`

Get the name of the referenced object. This method returns optional
because a reference to an external file might not have any path if the
file itself is the referenced component.

``` swift
var name: String?
```

### `absoluteString`

``` swift
var absoluteString: String
```

## Methods

### `component(named:)`

Reference a component of type `ReferenceType` in the
Components Object.

``` swift
public static func component(named name: String) -> Self
```

Example:

``` 
JSONReference<JSONSchema>.component(named: "greetings")
// encoded string: "#/components/schemas/greetings"
// Swift: `document.components.schemas["greetings"]`
```

### `` `internal`(path:) ``

Reference a path internal to this file but not within the Components Object
This is likely not what you are looking for. It is advisable to store reusable components
in the Components Object.

``` swift
public static func `internal`(path: Path) -> Self
```

> Important: The path does not contain a leading '\\\#'. Start with the root '/'.

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
