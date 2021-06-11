# take(\_:check:)

Create a validation or predicate function from a KeyPath
and a function operating on that value.

``` swift
public func take<T, U>(_ path: KeyPath<T, U>, check: @escaping (U) -> Bool) -> (ValidationContext<T>) -> Bool 
```

# take(\_:check:)

Create a validation or predicate function from a KeyPath
and a function operating on that value.

``` swift
public func take<T, U>(_ path: KeyPath<ValidationContext<T>, U>, check: @escaping (U) -> Bool) -> (ValidationContext<T>) -> Bool 
```
