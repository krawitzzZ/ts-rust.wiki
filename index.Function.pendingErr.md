[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / pendingErr

# Function: pendingErr()

> **pendingErr**\<`T`, `E`\>(`error`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/result.ts:175](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L175)

Creates a [PendingResult\\<T, E\>](../wiki/index.Interface.PendingResult) that resolves to
[Err](../wiki/index.TypeAlias.Err) containing the awaited error.

Takes an error or promise and wraps its resolved result in an [Err](../wiki/index.TypeAlias.Err),
ensuring the error type is `Awaited` to handle any `PromiseLike` input.

## Type Parameters

### T

`T`

The type of the potential value.

### E

`E`

The type of the input error or promise.

## Parameters

### error

The error or promise to wrap in [Err](../wiki/index.TypeAlias.Err).

`E` | [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`E`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>\>

## Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

A [PendingResult](../wiki/index.Interface.PendingResult) resolving to [Err](../wiki/index.TypeAlias.Err) with the awaited error.

### Example
```ts
const x = pendingErr<number, string>("failure");
const y = pendingErr<string, number>(Promise.resolve(42));

expect(await x).toStrictEqual(err("failure"));
expect(await y).toStrictEqual(err(42));
```
