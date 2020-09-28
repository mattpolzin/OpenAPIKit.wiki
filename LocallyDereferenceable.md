# LocallyDereferenceable

A dereferenceable type can be recursively looked up in
the `OpenAPI.Components` until there are no `JSONReferences`
left in it or any of its properties.

``` swift
public protocol LocallyDereferenceable
```

## Requirements

## DereferencedSelf

``` swift
associatedtype DereferencedSelf
```

## dereferenced(in:)

Remove all references from `self` by looking up each reference
in the given Components Object.

``` swift
func dereferenced(in components: OpenAPI.Components) throws -> DereferencedSelf
```

### Throws

`ReferenceError.cannotLookupRemoteReference` or `ReferenceError.missingOnLookup(name:key:)` depending on whether an unresolvable reference points to another file or just points to a component in the same file that cannot be found in the Components Object.
