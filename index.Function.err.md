[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / err

# Function: err()

## Call Signature

> **err**\<`T`\>(`error`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `void`\>

Defined in: [packages/std/src/result/result.ts:95](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L95)

Creates an [Err](../wiki/index.TypeAlias.Err) variant of a [Result](../wiki/index.TypeAlias.Result) with a `void` error.

Wraps `undefined` in a [CheckedError](../wiki/index.TypeAlias.CheckedError) within an [Err](../wiki/index.TypeAlias.Err),
indicating a failed outcome with no error value for a checked [Result](../wiki/index.TypeAlias.Result).

### Type Parameters

#### T

`T`

The type of the potential value.

### Parameters

#### error

`void`

The `void` error (typically omitted or `undefined`).

### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `void`\>

A [Result](../wiki/index.TypeAlias.Result) containing `undefined` as [Err](../wiki/index.TypeAlias.Err).

### Example
```ts
const x = err<number>();

expect(x.isErr()).toBe(true);
expect(x.unwrapErr().expected).toBeUndefined();
expect(x.unwrapErr().unexpected).toBeUndefined();
```

## Call Signature

> **err**\<`T`, `E`\>(`error`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/result/result.ts:122](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/result.ts#L122)

Creates an [Err](../wiki/index.TypeAlias.Err) variant of a [Result](../wiki/index.TypeAlias.Result) containing the given error.

Wraps the provided error in a [CheckedError](../wiki/index.TypeAlias.CheckedError) within an [Err](../wiki/index.TypeAlias.Err),
indicating a failed outcome for a checked [Result](../wiki/index.TypeAlias.Result). This function accepts
raw errors, [ResultError](../wiki/index.Class.ResultError), or [CheckedError](../wiki/index.TypeAlias.CheckedError).

- If called with an error of type `E`, it creates an [ExpectedError](../wiki/index.TypeAlias.ExpectedError) variant.
- If called with a [CheckedError](../wiki/index.TypeAlias.CheckedError), it uses the error as is.

### Type Parameters

#### T

`T`

The type of the potential value.

#### E

`E`

The type of the expected error.

### Parameters

#### error

The error to wrap in [Err](../wiki/index.TypeAlias.Err), as a raw `E`, [ResultError](../wiki/index.Class.ResultError), or [CheckedError](../wiki/index.TypeAlias.CheckedError).

`E` | [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>

### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

A [Result](../wiki/index.TypeAlias.Result) containing the error as [Err](../wiki/index.TypeAlias.Err).

### Example
```ts
const oops = new ResultError("err", ResultErrorKind.Unexpected);
const x = err<number, string>("failure");
const y = err<number, string>(oops);

expect(x.isErr()).toBe(true);
expect(x.unwrapErr().expected).toBe("failure");
expect(y.unwrapErr().unexpected).toBe(oops);
```
