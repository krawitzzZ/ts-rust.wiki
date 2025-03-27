[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / isResultError

# Function: isResultError()

> **isResultError**(`e`): `e is ResultError`

Defined in: [packages/std/src/result/error.ts:91](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L91)

Checks if a value is a [ResultError](../wiki/index.Class.ResultError), narrowing its type if true.

## Parameters

### e

`unknown`

The value to check.

## Returns

`e is ResultError`

`true` if the value is a [ResultError](../wiki/index.Class.ResultError), narrowing to `ResultError`.
