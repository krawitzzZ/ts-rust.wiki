[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / UnexpectedError

# Type Alias: UnexpectedError\<E\>

> **UnexpectedError**\<`E`\> = [`EitherError`](../wiki/index.Interface.EitherError)\<`E`\> & `object`

Defined in: [packages/std/src/result/interface.ts:59](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L59)

Represents an unexpected error of type [ResultError](../wiki/index.Class.ResultError) within a
[CheckedError](../wiki/index.TypeAlias.CheckedError).

## Type declaration

### expected

> `readonly` **expected**: `undefined`

### unexpected

> `readonly` **unexpected**: [`ResultError`](../wiki/index.Class.ResultError)

### get()

Retrieves the contained error value, either an expected error of type `E` or
an unexpected [ResultError](../wiki/index.Class.ResultError).

#### Returns

[`ResultError`](../wiki/index.Class.ResultError)

## Type Parameters

### E

`E`
