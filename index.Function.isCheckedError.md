[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / isCheckedError

# Function: isCheckedError()

> **isCheckedError**(`e`): `e is CheckedError<unknown>`

Defined in: [packages/std/src/result/error.ts:158](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L158)

Checks if a value is a [CheckedError](../wiki/index.TypeAlias.CheckedError), narrowing its type if true.

## Parameters

### e

`unknown`

The value to check.

## Returns

`e is CheckedError<unknown>`

`true` if the value is a [CheckedError](../wiki/index.TypeAlias.CheckedError), narrowing to
         `CheckedError<unknown>`.
