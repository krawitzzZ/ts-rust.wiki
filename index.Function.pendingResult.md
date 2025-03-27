[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / pendingResult

# Function: pendingResult()

> **pendingResult**\<`T`, `E`\>(`resultOrFactory`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<`T`, `E`\>

Defined in: [packages/std/src/result/result.ts:207](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L207)

Creates a [PendingResult\\<T, E\>](../wiki/index.Interface.PendingResult) from a result,
promise, or factory function.

Accepts a [Result](../wiki/index.TypeAlias.Result), a `Promise` resolving to a [Result](../wiki/index.TypeAlias.Result), or
a function returning either, and converts it into a pending result, handling
asynchronous resolution as needed.

## Type Parameters

### T

`T`

The type of the value in the result.

### E

`E`

The type of the expected error in the result.

## Parameters

### resultOrFactory

The [Result](../wiki/index.TypeAlias.Result), promise, or factory function producing a [Result](../wiki/index.TypeAlias.Result).

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>\> | () => Result\<T, E\> \| Promise\<Result\<T, E\>\>

## Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<`T`, `E`\>

A [PendingResult](../wiki/index.Interface.PendingResult) resolving to the provided or produced result.

### Example
```ts
const x = pendingResult(ok<number, string>(42));
const y = pendingResult(() => Promise.resolve(err<string, number>(42)));
const z = pendingResult(async () => err<string, boolean>(true));

expect(await x).toStrictEqual(ok(42));
expect(await y).toStrictEqual(err(42));
expect(await z).toStrictEqual(err(true));
```
