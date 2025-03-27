[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / pendingOk

# Function: pendingOk()

> **pendingOk**\<`T`, `E`\>(`value`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/result.ts:148](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L148)

Creates a [PendingResult\\<T, E\>](../wiki/index.Interface.PendingResult) that resolves to
[Ok](../wiki/index.TypeAlias.Ok) containing the awaited value.

Takes a value or promise and wraps its resolved result in an [Ok](../wiki/index.TypeAlias.Ok),
ensuring the value type is `Awaited` to handle any `PromiseLike` input.

## Type Parameters

### T

`T`

The type of the input value or promise.

### E

`E`

The type of the potential error.

## Parameters

### value

The value or promise to wrap in [Ok](../wiki/index.TypeAlias.Ok).

`T` | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`\>

## Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

A [PendingResult](../wiki/index.Interface.PendingResult) resolving to [Ok](../wiki/index.TypeAlias.Ok) with the awaited value.

### Example
```ts
const x = pendingOk<number, string>(42);
const y = pendingOk<string, number>(Promise.resolve("hello"));

expect(await x).toStrictEqual(ok(42));
expect(await y).toStrictEqual(ok("hello"));
```
