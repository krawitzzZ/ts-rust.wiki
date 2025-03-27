[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / none

# Function: none()

> **none**\<`T`\>(): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/option.ts:63](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L63)

Creates a [None](../wiki/index.TypeAlias.None) variant of an [Option](../wiki/index.TypeAlias.Option), representing the absence
of a value.

Produces an option indicating no value is present.

## Type Parameters

### T

`T`

The type of the absent value.

## Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

An [Option](../wiki/index.TypeAlias.Option) representing [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = none<number>();

expect(x.isNone()).toBe(true);
expect(() => x.expect("x is `None`")).toThrow("x is `None`");
```
