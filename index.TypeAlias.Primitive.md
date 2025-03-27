[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Primitive

# Type Alias: Primitive

> **Primitive** = `boolean` \| `string` \| `number` \| `bigint` \| `symbol` \| `null` \| `undefined`

Defined in: [packages/std/src/types.ts:157](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/types.ts#L157)

Represents all JavaScript **primitive** types.

A **primitive** is any value that is **not** an object and has no methods.
Primitives are immutable (except for `symbol` properties) and are compared
**by value**, not by reference.

The `Primitive` type includes:
- `boolean`
- `string`
- `number`
- `bigint`
- `symbol`
- `null`
- `undefined`

Objects, arrays, functions, and other reference types **are not** primitives.
Use this type to enforce that a value belongs to one of these fundamental types.
