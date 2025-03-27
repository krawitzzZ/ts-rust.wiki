[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / some

# Function: some()

> **some**\<`T`\>(`value`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/option.ts:42](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/option.ts#L42)

Creates a [Some](../wiki/index.TypeAlias.Some) variant of an [Option](../wiki/index.TypeAlias.Option) containing the given value.

Wraps the provided value in a [Some](../wiki/index.TypeAlias.Some), indicating the presence of a value.

## Type Parameters

### T

`T`

The type of the value.

## Parameters

### value

`T`

The value to wrap in [Some](../wiki/index.TypeAlias.Some).

## Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

An [Option](../wiki/index.TypeAlias.Option) containing the value as [Some](../wiki/index.TypeAlias.Some).

### Example
```ts
const x = some(42);

expect(x.isSome()).toBe(true);
expect(x.expect("Not 42")).toBe(42);
```
