[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / pendingSome

# Function: pendingSome()

> **pendingSome**\<`T`\>(`value`): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/option.ts:87](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L87)

Creates a [PendingOption\\<T\>](../wiki/index.Interface.PendingOption) that resolves to
[Some](../wiki/index.TypeAlias.Some) containing the awaited value.

Takes a value or promise and wraps its resolved result in a [Some](../wiki/index.TypeAlias.Some),
ensuring the value type is `Awaited` to handle any `PromiseLike` input.

## Type Parameters

### T

`T`

The type of the input value or promise.

## Parameters

### value

The value or promise to wrap in [Some](../wiki/index.TypeAlias.Some).

`T` | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`T`\>

## Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

A [PendingOption](../wiki/index.Interface.PendingOption) resolving to [Some](../wiki/index.TypeAlias.Some) with the awaited value.

### Example
```ts
const x = pendingSome(42);
const y = pendingSome(Promise.resolve("hello"));

expect(await x).toStrictEqual(some(42));
expect(await y).toStrictEqual(some("hello"));
```
