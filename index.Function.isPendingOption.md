[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / isPendingOption

# Function: isPendingOption()

> **isPendingOption**(`x`): `x is PendingOption<unknown>`

Defined in: [packages/std/src/option/option.ts:204](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L204)

Checks if a value is a [PendingOption](../wiki/index.Interface.PendingOption), narrowing its type to
`PendingOption<unknown>`.

This type guard verifies whether the input is a [PendingOption](../wiki/index.Interface.PendingOption),
indicating it wraps a `Promise` resolving to an [Option](../wiki/index.TypeAlias.Option)
(either [Some](../wiki/index.TypeAlias.Some) or [None](../wiki/index.TypeAlias.None)).

## Parameters

### x

`unknown`

The value to check.

## Returns

`x is PendingOption<unknown>`

`true` if the value is a [PendingOption](../wiki/index.Interface.PendingOption), narrowing to `PendingOption<unknown>`.

### Example
```ts
const x = pendingOption(some(42));
const y = pendingOption(none<number>());
const z = some(42); // Not a PendingOption

expect(isPendingOption(x)).toBe(true);
expect(isPendingOption(y)).toBe(true);
expect(isPendingOption(z)).toBe(false);

if (isPendingOption(x)) {
  expect(await x).toStrictEqual(some(42)); // Type narrowed to PendingOption<unknown>
}
```
