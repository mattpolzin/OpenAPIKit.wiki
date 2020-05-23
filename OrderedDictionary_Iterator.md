# OrderedDictionary.Iterator

``` swift
public struct Iterator: Sequence, IteratorProtocol
```

## Inheritance

`IteratorProtocol`, `Sequence`

## Initializers

### `init(_:)`

``` swift
fileprivate init(_ dictionary: OrderedDictionary)
```

## Properties

### `idxReciprocal`

``` swift
var idxReciprocal: Int
```

### `dictionary`

``` swift
let dictionary: OrderedDictionary
```

## Methods

### `next()`

``` swift
public mutating func next() -> (key: Key, value: Value)?
```
