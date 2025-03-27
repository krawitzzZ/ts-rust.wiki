[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / CheckedError

# Type Alias: CheckedError\<E\>

> **CheckedError**\<`E`\> = [`ExpectedError`](../wiki/index.TypeAlias.ExpectedError)\<`E`\> \| [`UnexpectedError`](../wiki/index.TypeAlias.UnexpectedError)\<`E`\>

Defined in: [packages/std/src/result/interface.ts:78](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L78)

A type representing the error state of a [Result](../wiki/index.TypeAlias.Result), containing either
an expected error of type `E` or an unexpected [ResultError](../wiki/index.Class.ResultError).

This type ensures exactly one error is present: either an expected error
(an anticipated failure of type `E`) or an unexpected error (a runtime or
exceptional failure). Use [isExpected](../wiki/index.Interface.EitherError#isexpected) or
[isUnexpected](../wiki/index.Interface.EitherError#isunexpected) to narrow the type if needed.

## Type Parameters

### E

`E`
