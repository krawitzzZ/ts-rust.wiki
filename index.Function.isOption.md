[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / isOption

# Function: isOption()

> **isOption**(`x`): `x is Option<unknown>`

Defined in: [packages/std/src/option/option.ts:174](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L174)

Checks if a value is an [Option](../wiki/index.TypeAlias.Option), narrowing its type to `Option<unknown>`.

This type guard verifies whether the input conforms to the [Optional](../wiki/index.Interface.Optional)
interface, indicating it is either a [Some](../wiki/index.TypeAlias.Some) or [None](../wiki/index.TypeAlias.None).

## Parameters

### x

`unknown`

The value to check.

## Returns

`x is Option<unknown>`

`true` if the value is an [Option](../wiki/index.TypeAlias.Option), narrowing to `Option<unknown>`.

### Example
```ts
const x = some(42);
const y = none<number>();
const z = "not an option";

expect(isOption(x)).toBe(true);
expect(isOption(y)).toBe(true);
expect(isOption(z)).toBe(false);

if (isOption(x)) {
  expect(x.isSome()).toBe(true); // Type narrowed to Option<unknown>
}
```
