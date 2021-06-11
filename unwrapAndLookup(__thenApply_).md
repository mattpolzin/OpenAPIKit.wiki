# unwrapAndLookup(\_:thenApply:)

Unwrap and look up the value pointed to by the KeyPath.
Fail with a `ValidationError` if the value is `nil` or
not found in the `Components` for the current document.

``` swift
public func unwrapAndLookup<T, U>(
    _ path: KeyPath<T, Either<JSONReference<U>, U>?>,
    thenApply validations: Validation<U>...
) -> (ValidationContext<T>) -> [ValidationError] 
```
