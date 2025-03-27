[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / pendingOption

# Function: pendingOption()

> **pendingOption**\<`T`\>(`optionOrFactory`): [`PendingOption`](../wiki/index.Interface.PendingOption)\<`T`\>

Defined in: [packages/std/src/option/option.ts:137](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L137)

Creates a [PendingOption\\<T\>](../wiki/index.Interface.PendingOption) from an option, promise,
or factory function.

Accepts an [Option](../wiki/index.TypeAlias.Option), a `Promise` resolving to an [Option](../wiki/index.TypeAlias.Option), or
a function returning either, and converts it into a pending option, handling
asynchronous resolution as needed.

## Type Parameters

### T

`T`

The type of the value in the option.

## Parameters

### optionOrFactory

The [Option](../wiki/index.TypeAlias.Option), promise, or factory function producing an [Option](../wiki/index.TypeAlias.Option).

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\> | () => Option\<T\> \| Promise\<Option\<T\>\>

## Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<`T`\>

A [PendingOption](../wiki/index.Interface.PendingOption) resolving to the provided or produced option.

### Example
```ts
const x = pendingOption(some(42));
const y = pendingOption(() => Promise.resolve(none<string>()));
const z = pendingOption(async () => some("thing"));

expect(await x).toStrictEqual(some(42));
expect(await y).toStrictEqual(none());
expect(await z).toStrictEqual(some("thing"));
```
