[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / SettledOption

# Type Alias: SettledOption\<T\>

> **SettledOption**\<`T`\> = [`Option`](../wiki/index.TypeAlias.Option)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:38](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L38)

A synchronous [Option](../wiki/index.TypeAlias.Option) where the contained value `T` is guaranteed to be
non-`PromiseLike`, ensuring immediate availability without awaiting.

This restricted [Option](../wiki/index.TypeAlias.Option) variant enforces synchronous values for methods
like [insert](../wiki/index.Interface.Optional#insert), [getOrInsert](../wiki/index.Interface.Optional#getorinsert),
and [getOrInsertWith](../wiki/index.Interface.Optional#getorinsertwith), which mutate the option.
Use it when you need a type-safe, synchronous option.

## Type Parameters

### T

`T`
