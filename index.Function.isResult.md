[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / isResult

# Function: isResult()

> **isResult**(`x`): `x is Result<unknown, unknown>`

Defined in: [packages/std/src/result/result.ts:245](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L245)

Checks if a value is a [Result](../wiki/index.TypeAlias.Result), narrowing its type to
`Result<unknown, unknown>`.

This type guard verifies whether the input conforms to the [Result](../wiki/index.TypeAlias.Result)
interface, indicating it is either an [Ok](../wiki/index.TypeAlias.Ok) or [Err](../wiki/index.TypeAlias.Err).

## Parameters

### x

`unknown`

The value to check.

## Returns

`x is Result<unknown, unknown>`

`true` if the value is a [Result](../wiki/index.TypeAlias.Result), narrowing to `Result<unknown, unknown>`.

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");
const z = "not a result";

expect(isResult(x)).toBe(true);
expect(isResult(y)).toBe(true);
expect(isResult(z)).toBe(false);

if (isResult(x)) {
  expect(x.isOk()).toBe(true); // Type narrowed to Result<unknown, unknown>
}
```
