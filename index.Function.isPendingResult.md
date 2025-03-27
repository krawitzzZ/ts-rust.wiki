[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / isPendingResult

# Function: isPendingResult()

> **isPendingResult**(`x`): `x is PendingResult<unknown, unknown>`

Defined in: [packages/std/src/result/result.ts:276](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L276)

Checks if a value is a [PendingResult](../wiki/index.Interface.PendingResult), narrowing its type to
`PendingResult<unknown, unknown>`.

This type guard verifies whether the input is a [PendingResult](../wiki/index.Interface.PendingResult),
indicating it wraps a `Promise` resolving to a [Result](../wiki/index.TypeAlias.Result)
(either [Ok](../wiki/index.TypeAlias.Ok) or [Err](../wiki/index.TypeAlias.Err)).

## Parameters

### x

`unknown`

The value to check.

## Returns

`x is PendingResult<unknown, unknown>`

`true` if the value is a [PendingResult](../wiki/index.Interface.PendingResult), narrowing to `PendingResult<unknown, unknown>`.

### Example
```ts
const x = pendingResult(ok<number, string>(42));
const y = pendingResult(err<number, string>("failure"));
const z = ok(42); // Not a PendingResult

expect(isPendingResult(x)).toBe(true);
expect(isPendingResult(y)).toBe(true);
expect(isPendingResult(z)).toBe(false);

if (isPendingResult(x)) {
  // Type narrowed to PendingResult<unknown, unknown>
  expect(await x).toStrictEqual(ok(42));
}
```
