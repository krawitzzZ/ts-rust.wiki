[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Cloneable

# Type Alias: Cloneable\<T\>

> **Cloneable**\<`T`\> = `T` *extends* [`Primitive`](../wiki/index.TypeAlias.Primitive) ? `T` : `T` *extends* [`Clone`](../wiki/index.Interface.Clone)\<`T`\> ? `T` : `never`

Defined in: [packages/std/src/types.ts:44](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/types.ts#L44)

Defines a type `T` that is **cloneable**, capable of being duplicated either
implicitly as a [Primitive](../wiki/index.TypeAlias.Primitive) or explicitly via a [Clone](../wiki/index.Interface.Clone) implementation.

The Cloneable type encompasses all values that can be cloned into a new,
independent instance. It is a union of:
- [Primitive](../wiki/index.TypeAlias.Primitive) type: JavaScript [primitives](../wiki/index.TypeAlias.Primitive) (e.g., `number`,
  `string`, `boolean`) that are inherently copied by value through assignment.
- [Clone](../wiki/index.Interface.Clone) types: Types that provide an explicit `clone()` method to create
  a duplicate instance of `T`.

Inspired by Rust's distinction between `Copy` and `Clone`, this type captures:
- **Implicit cloning**: For [Primitive](../wiki/index.TypeAlias.Primitive) types, where assignment
  (e.g., `let y = x`) creates a new copy due to their value semantics.
- **Explicit cloning**: For [Clone](../wiki/index.Interface.Clone) types, where a `clone()` method must be
  invoked to produce a new instance.

This type is broader than [Clone](../wiki/index.Interface.Clone) alone, as it includes both implicitly
copyable [primitives](../wiki/index.TypeAlias.Primitive) and explicitly cloneable types. For
non-primitive types, the `clone()` method should return a distinct instance,
though the depth of the copy (shallow or deep) depends on the implementation.

### Example
```ts
// Primitive satisfies Cloneable<number>
const num: Cloneable<number> = 42;
const numCopy = num; // Implicitly copied by value
console.log(numCopy === num); // true (same value)

// Class satisfies Cloneable<MyType> via Clone<MyType>
class MyType implements Clone<MyType> {
  constructor(public value: number) {}
  clone(): MyType {
    return new MyType(this.value);
  }
}
const original = new MyType(42);
const duplicate = original.clone();
console.log(duplicate.value === original.value); // true (same value)
console.log(duplicate !== original); // true (different reference)
```

## Type Parameters

### T

`T`
