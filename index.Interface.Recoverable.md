[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Recoverable

# Interface: Recoverable\<T\>

Defined in: [packages/std/src/types.ts:132](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/types.ts#L132)

Defines a type `T` that is **recoverable**, providing error handling capabilities
for potentially failing operations.

The Recoverable interface ensures that any type implementing it can handle
errors gracefully through the `catch` method, allowing for fallback values or
alternative logic when operations fail. The type parameter `T` represents the
successful result type that would be produced in the absence of errors.

Similar to JavaScript's Promise error handling pattern, this interface standardizes
error recovery across different implementation types. It allows consuming code to
safely handle both the successful and error paths without needing to know the
specific error handling mechanisms of the underlying implementation.

The `T` type parameter represents the successful value type that will be resolved
if no error occurs. The `R` type parameter in the `catch` method represents the
type that will be produced by the error handler when an error is caught.

### Example
```ts
class Result<T> implements Recoverable<T> {
  constructor(private value: T | Error) {}

  catch<R>(onrejected: (reason: unknown) => R): Promise<T | R> {
    if (this.value instanceof Error) {
      return Promise.resolve(onrejected(this.value));
    }
    return Promise.resolve(this.value);
  }
}

// Success case
const success = new Result<number>(42);
const value = await success.catch(err => -1);
expect(value).toBe(42); // Original value returned

// Error case
const failure = new Result<number>(new Error("Failed"));
const fallback = await failure.catch(err => -1);
expect(fallback).toBe(-1); // Fallback value from error handler
```

## Extended by

- [`PendingOption`](../wiki/index.Interface.PendingOption)
- [`PendingResult`](../wiki/index.Interface.PendingResult)

## Type Parameters

### T

`T`

## Methods

### catch()

> **catch**\<`R`\>(`onrejected`?): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T` \| `R`\>

Defined in: [packages/std/src/types.ts:133](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/types.ts#L133)

#### Type Parameters

##### R

`R` = `never`

#### Parameters

##### onrejected?

(`reason`) => `R` \| `PromiseLike`\<`R`\>

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T` \| `R`\>
