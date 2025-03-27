[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / ok

# Function: ok()

## Call Signature

> **ok**\<`E`\>(`value`): [`Result`](../wiki/index.TypeAlias.Result)\<`void`, `E`\>

Defined in: [packages/std/src/result/result.ts:51](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L51)

Creates an [Ok](../wiki/index.TypeAlias.Ok) variant of a [Result](../wiki/index.TypeAlias.Result) with a `void` value.

Wraps `undefined` in an [Ok](../wiki/index.TypeAlias.Ok), indicating a successful outcome with
no value (`void`) for a checked [Result](../wiki/index.TypeAlias.Result).

### Type Parameters

#### E

`E`

The type of the potential error.

### Parameters

#### value

`void`

The `void` value (typically omitted or `undefined`).

### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`void`, `E`\>

A [Result](../wiki/index.TypeAlias.Result) containing `undefined` as [Ok](../wiki/index.TypeAlias.Ok).

### Example
```ts
const x = ok<string>();

expect(x.isOk()).toBe(true);
expect(x.unwrap()).toBeUndefined();
```

## Call Signature

> **ok**\<`T`, `E`\>(`value`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/result/result.ts:71](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L71)

Creates an [Ok](../wiki/index.TypeAlias.Ok) variant of a [Result](../wiki/index.TypeAlias.Result) containing the given value.

Wraps the provided value in an [Ok](../wiki/index.TypeAlias.Ok), indicating a successful outcome
for a checked [Result](../wiki/index.TypeAlias.Result).

### Type Parameters

#### T

`T`

The type of the value.

#### E

`E`

The type of the potential error.

### Parameters

#### value

`T`

The value to wrap in [Ok](../wiki/index.TypeAlias.Ok).

### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

A [Result](../wiki/index.TypeAlias.Result) containing the value as [Ok](../wiki/index.TypeAlias.Ok).

### Example
```ts
const x = ok<number, string>(42);

expect(x.isOk()).toBe(true);
expect(x.unwrap()).toBe(42);
```
