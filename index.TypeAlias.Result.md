[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Result

# Type Alias: Result\<T, E\>

> **Result**\<`T`, `E`\> = [`Ok`](../wiki/index.TypeAlias.Ok)\<`T`, `E`\> \| [`Err`](../wiki/index.TypeAlias.Err)\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:32](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L32)

A type representing the outcome of an operation, either a success
([Ok](../wiki/index.TypeAlias.Ok)) or a checked failure ([Err](../wiki/index.TypeAlias.Err)).

Inspired by Rust’s
[Result](https://doc.rust-lang.org/std/result/enum.Result.html), this
type provides a type-safe way to handle computations that may succeed with
a value of type `T` or fail with a checked error of type `E`, distinguishing
expected and unexpected failures via [CheckedError](../wiki/index.TypeAlias.CheckedError).

## Type Parameters

### T

`T`

### E

`E`
