[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Option

# Type Alias: Option\<T\>

> **Option**\<`T`\> = [`Some`](../wiki/index.TypeAlias.Some)\<`T`\> \| [`None`](../wiki/index.TypeAlias.None)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:27](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L27)

A type that represents either a value ([Some\\<T\>](../wiki/index.TypeAlias.Some)) or
no value ([None\\<T\>](../wiki/index.TypeAlias.None)).

Inspired by Rust's [Option](https://doc.rust-lang.org/std/option/enum.Option.html),
it is used to handle values that may or may not be present, avoiding null or undefined
checks. This is a union of [Some](../wiki/index.TypeAlias.Some) and [None](../wiki/index.TypeAlias.None) variants.

## Type Parameters

### T

`T`
