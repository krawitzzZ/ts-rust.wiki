[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / pendingNone

# Function: pendingNone()

> **pendingNone**\<`T`\>(): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/option.ts:110](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L110)

Creates a [PendingOption\\<T\>](../wiki/index.Interface.PendingOption) that resolves to [None](../wiki/index.TypeAlias.None).

Produces a pending option representing the absence of a value, with the type
resolved to `Awaited` for consistency with asynchronous operations.

## Type Parameters

### T

`T`

The type of the absent value.

## Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

A [PendingOption](../wiki/index.Interface.PendingOption) resolving to [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = pendingNone<number>();

expect(await x).toStrictEqual(none());
expect((await x).isNone()).toBe(true);
```
