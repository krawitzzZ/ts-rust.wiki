[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / ExpectedError

# Type Alias: ExpectedError\<E\>

> **ExpectedError**\<`E`\> = [`EitherError`](../wiki/index.Interface.EitherError)\<`E`\> & `object`

Defined in: [packages/std/src/result/interface.ts:45](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L45)

Represents an expected error of type `E` within a [CheckedError](../wiki/index.TypeAlias.CheckedError).

## Type declaration

### expected

> `readonly` **expected**: `E`

### unexpected

> `readonly` **unexpected**: `undefined`

### get()

Retrieves the contained error value, either an expected error of type `E` or
an unexpected [ResultError](../wiki/index.Class.ResultError).

#### Returns

`E`

## Type Parameters

### E

`E`
