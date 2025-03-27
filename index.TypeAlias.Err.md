[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Err

# Type Alias: Err\<T, E\>

> **Err**\<`T`, `E`\> = [`Resultant`](../wiki/index.Interface.Resultant)\<`T`, `E`\> & `object`

Defined in: [packages/std/src/result/interface.ts:20](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L20)

Represents a failed outcome of a [Result](../wiki/index.TypeAlias.Result), holding a [CheckedError](../wiki/index.TypeAlias.CheckedError)
of type `E`.

This type ensures errors are checked, distinguishing between expected errors
of type `E` and unexpected runtime failures wrapped in [ResultError](../wiki/index.Class.ResultError).

## Type declaration

### error

> `readonly` **error**: [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>

## Type Parameters

### T

`T`

### E

`E`
