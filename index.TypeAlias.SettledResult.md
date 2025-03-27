[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / SettledResult

# Type Alias: SettledResult\<T, E\>

> **SettledResult**\<`T`, `E`\> = [`Ok`](../wiki/index.TypeAlias.Ok)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\> \| [`Err`](../wiki/index.TypeAlias.Err)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:38](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L38)

A [Result](../wiki/index.TypeAlias.Result) type where both the value (`T`) and error (`E`) types have
been resolved from potential `PromiseLike` types to their awaited forms.

## Type Parameters

### T

`T`

### E

`E`
