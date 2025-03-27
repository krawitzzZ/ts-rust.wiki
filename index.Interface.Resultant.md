[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Resultant

# Interface: Resultant\<T, E\>

Defined in: [packages/std/src/result/interface.ts:113](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L113)

Interface representing the resultant state of an operation, either a success
([Ok\\<T\>](../wiki/index.TypeAlias.Ok)) or an error ([Err\\<E\>](../wiki/index.TypeAlias.Err)).

Inspired by Rust’s [Result](https://doc.rust-lang.org/std/result/enum.Result.html),
it provides a type-safe alternative to exceptions for handling success or
failure outcomes.

## Type Parameters

### T

`T`

### E

`E`

## Methods

### and()

> **and**\<`U`\>(`x`): [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

Defined in: [packages/std/src/result/interface.ts:129](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L129)

Returns `x` if this result is [Ok](../wiki/index.TypeAlias.Ok), otherwise returns the [Err](../wiki/index.TypeAlias.Err)
value of self.

### Example
```ts
const x = ok<number, string>(1);
const y = ok<number, string>(2);
const z = err<number, string>("failure");

expect(x.and(y)).toStrictEqual(ok(2));
expect(x.and(z)).toStrictEqual(err("failure"));
expect(z.and(x)).toStrictEqual(err("failure"));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### x

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

***

### andThen()

> **andThen**\<`U`\>(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

Defined in: [packages/std/src/result/interface.ts:144](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L144)

Applies `f` to the value if this result is [Ok](../wiki/index.TypeAlias.Ok) and returns its result,
otherwise returns the [Err](../wiki/index.TypeAlias.Err) value of self.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.andThen(n => ok(n * 2))).toStrictEqual(ok(4));
expect(y.andThen(n => ok(n * 2))).toStrictEqual(err("failure"));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

***

### check()

> **check**(`this`): readonly \[`false`, [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>\]

Defined in: [packages/std/src/result/interface.ts:164](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L164)

Inspects this result’s state, returning a tuple indicating success and either the value or error.

### Notes
- Returns `[true, T]` if this is an [Ok](../wiki/index.TypeAlias.Ok), or `[false, CheckedError<E>]`
  if this is an [Err](../wiki/index.TypeAlias.Err).
- Never throws, providing a safe way to access the result’s state without
  unwrapping.

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

expect(x.check()).toEqual([true, 42]);
expect(y.check()).toEqual([false, expect.objectContaining({ expected: "failure" })]);
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

#### Returns

readonly \[`false`, [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>\]

***

### clone()

> **clone**\<`U`, `F`\>(`this`): [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

Defined in: [packages/std/src/result/interface.ts:186](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L186)

Returns a deep copy of the [Result](../wiki/index.TypeAlias.Result).

Only available on [Result](../wiki/index.TypeAlias.Result)s with [Cloneable](../wiki/index.TypeAlias.Cloneable) value and error.

### Example
```ts
const x = ok(1);
const y = ok({ a: 1, clone: () => ({ a: 0 }) });

expect(x.clone()).toStrictEqual(ok(1));
expect(x.clone()).not.toBe(x); // Different reference
expect(x.clone().unwrap()).toBe(1);
expect(y.clone()).toStrictEqual(ok({ a: 0 }));
```

#### Type Parameters

##### U

`U`

##### F

`F`

#### Parameters

##### this

[`Result`](../wiki/index.TypeAlias.Result)\<[`Cloneable`](../wiki/index.TypeAlias.Cloneable)\<`U`\>, [`Cloneable`](../wiki/index.TypeAlias.Cloneable)\<`F`\>\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

***

### copy()

> **copy**(): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:201](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L201)

Returns a shallow copy of the [Result](../wiki/index.TypeAlias.Result).

### Example
```ts
const value = { a: 1 };
const x = ok<{ a: number }, string>(value);

expect(x.copy()).toStrictEqual(ok({ a: 1 }));
expect(x.copy()).not.toBe(x); // Different result reference
expect(x.copy().unwrap()).toBe(value); // Same value reference
```

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

***

### err()

> **err**(`this`): [`Option`](../wiki/index.TypeAlias.Option)\<`E`\>

Defined in: [packages/std/src/result/interface.ts:223](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L223)

Converts this [Result](../wiki/index.TypeAlias.Result) to an [Option\\<E\>](../wiki/index.TypeAlias.Option) containing
the error, if present.

Returns [Some](../wiki/index.TypeAlias.Some) with the error value if this is an [Err](../wiki/index.TypeAlias.Err), or
[None](../wiki/index.TypeAlias.None) if this is an [Ok](../wiki/index.TypeAlias.Ok).

### Notes
- Extracts the error from [CheckedError](../wiki/index.TypeAlias.CheckedError) if it’s an [ExpectedError](../wiki/index.TypeAlias.ExpectedError);
  returns [None](../wiki/index.TypeAlias.None) for [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

### Example
```ts
const x = ok<number, string>(1);
const y = err<number, string>("failure");

expect(x.err()).toStrictEqual(none());
expect(y.err()).toStrictEqual(some("failure"));
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`E`\>

***

### expect()

> **expect**(`this`, `msg`?): `T`

Defined in: [packages/std/src/result/interface.ts:241](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L241)

Retrieves the value if this result is an [Ok](../wiki/index.TypeAlias.Ok), or throws a
[ResultError](../wiki/index.Class.ResultError) with an optional message if it’s an [Err](../wiki/index.TypeAlias.Err).

## Throws
- [ResultError](../wiki/index.Class.ResultError) if this result is an [Err](../wiki/index.TypeAlias.Err)

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

expect(x.expect("Failed!")).toBe(42);
expect(() => y.expect("Failed!")).toThrow(ResultError);
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### msg?

`string`

#### Returns

`T`

***

### expectErr()

> **expectErr**(`this`, `msg`?): [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>

Defined in: [packages/std/src/result/interface.ts:260](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L260)

Retrieves the error if this result is an [Err](../wiki/index.TypeAlias.Err), or throws a
[ResultError](../wiki/index.Class.ResultError) with an optional message if it’s an [Ok](../wiki/index.TypeAlias.Ok).

## Throws
- [ResultError](../wiki/index.Class.ResultError) if this result is an [Ok](../wiki/index.TypeAlias.Ok)

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

expect(() => x.expectErr("Failed!")).toThrow(ResultError);
expect(isCheckedError(y.expectErr("Failed!"))).toBe(true);
expect(y.expectErr("Failed!").expected).toBe("failure");
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### msg?

`string`

#### Returns

[`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>

***

### flatten()

> **flatten**\<`U`, `F`\>(`this`): [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

Defined in: [packages/std/src/result/interface.ts:277](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L277)

Flattens a nested result (`Result<Result<T, E>, E>`) into a single result
(`Result<T, E>`).

### Example
```ts
const x: Result<Result<Result<number, string>, string>, string> = ok(ok(ok(6)));
const y: Result<Result<number, string>, string> = x.flatten();
const z: Result<Result<number, string>, string> = err("oops");

expect(x.flatten()).toStrictEqual(ok(ok(6)));
expect(y.flatten()).toStrictEqual(ok(6));
expect(z.flatten().expected).toBe("oops");
```

#### Type Parameters

##### U

`U`

##### F

`F`

#### Parameters

##### this

[`Result`](../wiki/index.TypeAlias.Result)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>, `F`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

***

### inspect()

> **inspect**(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:300](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L300)

Calls `f` with the value if this result is an [Ok](../wiki/index.TypeAlias.Ok), then returns
a copy of this result.

### Notes
- Returns a new [Result](../wiki/index.TypeAlias.Result) instance, not the original reference.
- If `f` throws or returns a `Promise` that rejects, the error is ignored.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");
let sideEffect = 0;

expect(x.inspect(n => (sideEffect = n))).toStrictEqual(ok(2));
expect(x.inspect(_ => { throw new Error() })).toStrictEqual(ok(2));
expect(sideEffect).toBe(2);
expect(y.inspect(n => (sideEffect = n))).toStrictEqual(err("failure"));
expect(sideEffect).toBe(2); // Unchanged
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

***

### inspectErr()

> **inspectErr**(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:324](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L324)

Calls `f` with the value if this result is an [Err](../wiki/index.TypeAlias.Err), then returns
a copy of this result.

### Notes
- Returns a new [Result](../wiki/index.TypeAlias.Result) instance, not the original reference.
- If `f` throws or returns a `Promise` that rejects, the error is ignored.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");
let sideEffect = 0;

expect(x.inspect(n => (sideEffect = n))).toStrictEqual(ok(2));
expect(x.inspect(_ => { throw new Error() })).toStrictEqual(ok(2));
expect(sideEffect).toBe(0);
expect(y.inspect(n => (sideEffect = n))).toStrictEqual(err("failure"));
expect(y.inspect(_ => { throw new Error() })).toStrictEqual(err("failure"));
expect(sideEffect).toBe(2);
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

***

### isErr()

> **isErr**(): `this is Err<T, E>`

Defined in: [packages/std/src/result/interface.ts:339](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L339)

Checks if this result is an [Err](../wiki/index.TypeAlias.Err), narrowing its type to
[Err](../wiki/index.TypeAlias.Err) if true.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.isErr()).toBe(false);
expect(y.isErr()).toBe(true);
```

#### Returns

`this is Err<T, E>`

***

### isErrAnd()

> **isErrAnd**(`f`): `this is Resultant<T, E> & { error: CheckedError<E> } & boolean`

Defined in: [packages/std/src/result/interface.ts:358](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L358)

Returns `true` if the result is [Err](../wiki/index.TypeAlias.Err) and `f` returns `true`
for the contained error.

### Notes
- *Default*: If `f` throws, `false` is returned.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.isErrAnd(e => e.expected === "failure")).toBe(false);
expect(y.isErrAnd(e => e.expected === "failure")).toBe(true);
expect(y.isErrAnd(e => Boolean(e.unexpected))).toBe(false);
```

#### Parameters

##### f

(`x`) => `boolean`

#### Returns

`this is Resultant<T, E> & { error: CheckedError<E> } & boolean`

***

### isOk()

> **isOk**(): `this is Ok<T, E>`

Defined in: [packages/std/src/result/interface.ts:373](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L373)

Checks if this result is an [Ok](../wiki/index.TypeAlias.Ok), narrowing its type to
[Ok](../wiki/index.TypeAlias.Ok) if true.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.isOk()).toBe(true);
expect(y.isOk()).toBe(false);
```

#### Returns

`this is Ok<T, E>`

***

### isOkAnd()

> **isOkAnd**(`f`): `this is Resultant<T, E> & { value: T } & boolean`

Defined in: [packages/std/src/result/interface.ts:392](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L392)

Returns `true` if the result is [Ok](../wiki/index.TypeAlias.Ok) and `f` returns `true`
for the contained value.

### Notes
- *Default*: If `f` throws, `false` is returned.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.isOkAnd(n => n > 0)).toBe(true);
expect(x.isOkAnd(n => n < 0)).toBe(false);
expect(y.isOkAnd(n => true)).toBe(false);
```

#### Parameters

##### f

(`x`) => `boolean`

#### Returns

`this is Resultant<T, E> & { value: T } & boolean`

***

### iter()

> **iter**(): `IterableIterator`\<`T`, `T`, `void`\>

Defined in: [packages/std/src/result/interface.ts:419](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L419)

Returns an iterator over this result’s value, yielding it if [Ok](../wiki/index.TypeAlias.Ok)
or nothing if [Err](../wiki/index.TypeAlias.Err).

### Notes
- Yields exactly one item for [Ok](../wiki/index.TypeAlias.Ok), or zero items for [Err](../wiki/index.TypeAlias.Err).
- Compatible with `for...of` loops and spread operators.
- Ignores the error value in [Err](../wiki/index.TypeAlias.Err) cases, focusing only on the success case.

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

const iterX = x.iter();
expect(iterX.next()).toEqual({ value: 42, done: false });
expect(iterX.next()).toEqual({ done: true });

const iterY = y.iter();
expect(iterY.next()).toEqual({ done: true });

expect([...x.iter()]).toEqual([42]);
expect([...y.iter()]).toEqual([]);
```

#### Returns

`IterableIterator`\<`T`, `T`, `void`\>

***

### map()

> **map**\<`U`\>(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

Defined in: [packages/std/src/result/interface.ts:439](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L439)

Transforms this result by applying `f` to the value if it’s an [Ok](../wiki/index.TypeAlias.Ok),
or preserves the [Err](../wiki/index.TypeAlias.Err) unchanged.

### Notes
- If `f` throws, returns an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError)
  containing the original error.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.map(n => n * 2)).toStrictEqual(ok(4));
expect(x.map(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
expect(y.map(n => n * 2)).toStrictEqual(err("failure"));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>

***

### mapAll()

#### Call Signature

> **mapAll**\<`U`, `F`\>(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

Defined in: [packages/std/src/result/interface.ts:463](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L463)

Maps this result by applying a callback to its full state, executing the
callback for both [Ok](../wiki/index.TypeAlias.Ok) and [Err](../wiki/index.TypeAlias.Err), returning a new [Result](../wiki/index.TypeAlias.Result).

Unlike [andThen](../wiki/#andthen), which only invokes the callback
for [Ok](../wiki/index.TypeAlias.Ok), this method always calls `f`, passing the entire [Result](../wiki/index.TypeAlias.Result)
as its argument.

### Notes
- If `f` throws an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError) is returned.

### Example
```ts
const okRes = ok<number, string>(42);
const errRes = err<number, string>("failure");

expect(okRes.mapAll(res => ok(res.unwrapOr(0) + 1))).toStrictEqual(ok(43));
expect(errRes.mapAll(res => ok(res.unwrapOr(0) + 1))).toStrictEqual(ok(1));
expect(okRes.mapAll(res => res.isOk() ? ok("success") : err("fail"))).toStrictEqual(ok("success"));
expect(errRes.mapAll(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
```

##### Type Parameters

###### U

`U`

###### F

`F`

##### Parameters

###### f

(`x`) => [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

##### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>

#### Call Signature

> **mapAll**\<`U`, `F`\>(`f`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:495](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L495)

Maps this result by applying a callback to its full state, executing the
callback for both [Ok](../wiki/index.TypeAlias.Ok) and [Err](../wiki/index.TypeAlias.Err), returning a new
[PendingResult](../wiki/index.Interface.PendingResult).

Unlike [andThen](../wiki/#andthen), which only invokes the callback
for [Ok](../wiki/index.TypeAlias.Ok), this method always calls `f`, passing the entire
[Result](../wiki/index.TypeAlias.Result) as its argument.

### Notes
- If `f` returns a `Promise` that rejects, the resulting [PendingResult](../wiki/index.Interface.PendingResult)
  resolves to an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

### Example
```ts
const okRes = ok<number, string>(42);
const errRes = err<number, string>("failure");

const mappedOk = okRes.mapAll(res => Promise.resolve(ok(res.unwrapOr(0) + 1)));
expect(await mappedOk).toStrictEqual(ok(43));

const mappedErr = errRes.mapAll(res => Promise.resolve(ok(res.unwrapOr(0) + 1)));
expect(await mappedErr).toStrictEqual(ok(1));

const mappedCheck = okRes.mapAll(res => Promise.resolve(res.isOk() ? ok("success") : err("fail")));
expect(await mappedCheck).toStrictEqual(ok("success"));

const mappedThrow = errRes.mapAll(() => Promise.reject(new Error("boom")));
expect((await mappedThrow).unwrapErr().unexpected).toBeDefined();
```

##### Type Parameters

###### U

`U`

###### F

`F`

##### Parameters

###### f

(`x`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>

##### Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### mapErr()

> **mapErr**\<`F`\>(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

Defined in: [packages/std/src/result/interface.ts:519](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L519)

Transforms this result by applying `f` to the error if it’s an [Err](../wiki/index.TypeAlias.Err)
with an expected error, or preserves the [Ok](../wiki/index.TypeAlias.Ok) unchanged.

### Notes
- If `f` throws, returns an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError)
  containing the original error.
- If this is an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError), `f` is not called,
  and the original error is preserved.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.mapErr(e => e.length)).toStrictEqual(ok(2));
expect(y.mapErr(e => e.length)).toStrictEqual(err(7));
expect(y.mapErr(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
```

#### Type Parameters

##### F

`F`

#### Parameters

##### f

(`e`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

***

### mapOr()

> **mapOr**\<`U`\>(`this`, `def`, `f`): `U`

Defined in: [packages/std/src/result/interface.ts:537](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L537)

Returns `f` applied to the value if [Ok](../wiki/index.TypeAlias.Ok), otherwise returns `def`.

### Notes
- *Default*: If `f` throws, returns `def`.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.mapOr(0, n => n * 2)).toBe(4);
expect(x.mapOr(0, () => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
expect(y.mapOr(0, n => n * 2)).toBe(0);
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### def

[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

#### Returns

`U`

***

### mapOrElse()

> **mapOrElse**\<`U`\>(`this`, `mkDef`, `f`): `U`

Defined in: [packages/std/src/result/interface.ts:566](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L566)

Returns `f` applied to the contained value if [Ok](../wiki/index.TypeAlias.Ok), otherwise
returns the result of `mkDef`.

## Throws
- [ResultError](../wiki/index.Class.ResultError) if `mkDef` is called and throws an exception, with
  the original error set as [ResultError.reason](../wiki/index.Class.OptionError#reason).

### Notes
- If `f` throws, the error is silently ignored, and the result of `mkDef`
  is returned.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.mapOrElse(() => 0, n => n * 2)).toBe(4);
expect(x.mapOrElse(() => 1, () => { throw new Error("boom") })).toBe(1);
expect(() => y.mapOrElse(() => { throw new Error("boom") }, n => n * 2)).toThrow(ResultError);
expect(y.mapOrElse(() => 0, n => n * 2)).toBe(0);
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### mkDef

() => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

#### Returns

`U`

***

### match()

> **match**\<`U`, `F`\>(`this`, `f`, `g`): `U` \| `F`

Defined in: [packages/std/src/result/interface.ts:595](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L595)

Matches this result, returning `f` applied to the value if [Ok](../wiki/index.TypeAlias.Ok),
or `g` applied to the [CheckedError](../wiki/index.TypeAlias.CheckedError) if [Err](../wiki/index.TypeAlias.Err).

## Throws
- [ResultError](../wiki/index.Class.ResultError) if `f` or `g` throws an exception, with the original
  error set as [ResultError.reason](../wiki/index.Class.OptionError#reason).

### Notes
- If `f` or `g` return a `Promise` that rejects, the caller is responsible
  for handling the rejection.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.match(n => n * 2, () => 0)).toBe(4);
expect(() => x.match(_ => { throw new Error() }, () => 0)).toThrow(ResultError);
expect(y.match(n => n * 2, e => e.expected.length)).toBe(7);
expect(() => y.match(n => n * 2, () => { throw new Error() })).toThrow(ResultError);
```

#### Type Parameters

##### U

`U`

##### F

`F` = `U`

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

##### g

(`e`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>

#### Returns

`U` \| `F`

***

### ok()

> **ok**(): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/result/interface.ts:616](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L616)

Converts this result to an [Option](../wiki/index.TypeAlias.Option), discarding the error if present.

Maps [Ok(v)](../wiki/index.TypeAlias.Ok) to [Some(v)](../wiki/index.TypeAlias.Some) and [Err(e)](../wiki/index.TypeAlias.Err)
to [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.ok()).toStrictEqual(some(2));
expect(y.ok()).toStrictEqual(none());
```

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### or()

> **or**\<`F`\>(`x`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

Defined in: [packages/std/src/result/interface.ts:632](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L632)

Returns the current result if it is [Ok](../wiki/index.TypeAlias.Ok), otherwise returns `x`.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.or(ok(3))).toStrictEqual(ok(2));
expect(x.or(err("failure"))).toStrictEqual(ok(2));
expect(y.or(ok(3))).toStrictEqual(ok(3));
expect(y.or(err("another one"))).toStrictEqual(err("failure"));
```

#### Type Parameters

##### F

`F`

#### Parameters

##### x

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

***

### orElse()

> **orElse**\<`F`\>(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

Defined in: [packages/std/src/result/interface.ts:652](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L652)

Returns the current result if [Ok](../wiki/index.TypeAlias.Ok), otherwise returns the result of `f`.

### Notes
- If `f` throws, returns an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError)
  containing the original error.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.orElse(() => ok(3))).toStrictEqual(ok(2));
expect(y.orElse(() => ok(3))).toStrictEqual(ok(3));
expect(y.orElse(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
expect(y.orElse(() => err("another one"))).toStrictEqual(err("another one"));
```

#### Type Parameters

##### F

`F`

#### Parameters

##### f

() => [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>

***

### tap()

> **tap**(`f`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:675](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L675)

Executes `f` with a copy of this result, then returns a new copy unchanged.

Useful for side-effects like logging, works with both [Ok](../wiki/index.TypeAlias.Ok) and [Err](../wiki/index.TypeAlias.Err).

### Notes
- If `f` throws or rejects, the error is silently ignored.
- If `f` returns a promise, the promise is not awaited before returning.

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");
let log = "";

expect(x.tap(res => (log = res.toString()))).toStrictEqual(ok(42));
expect(log).toBe("Ok { 42 }");
expect(y.tap(res => (log = res.toString()))).toStrictEqual(err("failure"));
expect(log).toBe("Err { 'failure' }");
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

***

### toPending()

> **toPending**(): [`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:697](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L697)

Converts this result to a [PendingResult](../wiki/index.Interface.PendingResult) using a shallow
[copy](../wiki/#copy) of its current state.

### Notes
- Useful for transposing a result with a `PromiseLike` value to
  a [PendingResult](../wiki/index.Interface.PendingResult) with an `Awaited` value.

### Example
```ts
const value = { a: 1 };
const x = ok<{ a: number }, string>(value);
const pendingX = x.toPending();

expect(isPendingResult(pendingX)).toBe(true);
expect(await pendingX).toStrictEqual(ok({ a: 1 }));
value.a = 2;
expect(await pendingX).toStrictEqual(ok({ a: 2 }));
```

#### Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

***

### toPendingCloned()

> **toPendingCloned**(`this`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:720](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L720)

Converts this result to a [PendingResult](../wiki/index.Interface.PendingResult) using a deep
[clone](../wiki/#clone) of its current state.

### Notes
- Useful for transposing a result with a `PromiseLike` value to
  a [PendingResult](../wiki/index.Interface.PendingResult) with an `Awaited` value, preserving independence
  from the original data.

### Example
```ts
const value = { a: 1, clone: () => ({ a: 0 }) };
const x = ok(value);
const pendingX = x.toPendingCloned();

expect(isPendingResult(pendingX)).toBe(true);
expect((await pendingX).unwrap()).toStrictEqual({ a: 0 });
value.a = 42;
expect((await pendingX).unwrap()).toStrictEqual({ a: 0 });
```

#### Parameters

##### this

[`Result`](../wiki/index.TypeAlias.Result)\<[`Cloneable`](../wiki/index.TypeAlias.Cloneable)\<`T`\>, [`Cloneable`](../wiki/index.TypeAlias.Cloneable)\<`E`\>\>

#### Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

***

### toString()

> **toString**(): `string`

Defined in: [packages/std/src/result/interface.ts:737](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L737)

Generates a string representation of this result,
reflecting its current state.

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("error");

expect(x.toString()).toBe("Ok { 2 }");
expect(y.toString()).toBe("Err { 'error' }");
```

#### Returns

`string`

***

### transpose()

> **transpose**\<`U`, `F`\>(`this`): [`Option`](../wiki/index.TypeAlias.Option)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>

Defined in: [packages/std/src/result/interface.ts:757](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L757)

Transposes a [Result](../wiki/index.TypeAlias.Result) of an [Option](../wiki/index.TypeAlias.Option) into an [Option](../wiki/index.TypeAlias.Option)
of a [Result](../wiki/index.TypeAlias.Result).

Maps `Ok(None)` to `None`, `Ok(Some(_))` to `Some(Ok(_))` and
`Err(_)` to `Some(Err(_))`.

### Example
```ts
const x = ok<Option<number>, string>(none());
const y = ok<Option<number>, string>(some(2));
const z = err<Option<number>, string>("error");

expect(x.transpose()).toStrictEqual(none());
expect(y.transpose()).toStrictEqual(some(ok(2)));
expect(z.transpose()).toStrictEqual(some(err("error")));
```

#### Type Parameters

##### U

`U`

##### F

`F`

#### Parameters

##### this

[`Result`](../wiki/index.TypeAlias.Result)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>, `F`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>

***

### try()

> **try**(`this`): readonly \[`false`, [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>, `undefined`\]

Defined in: [packages/std/src/result/interface.ts:781](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L781)

Extracts this result’s state, returning a tuple with a success flag, error,
and value.

Inspired by the [Try Operator](https://github.com/arthurfiorette/proposal-try-operator)
proposal.

### Notes
- Returns `[true, undefined, T]` if this is an [Ok](../wiki/index.TypeAlias.Ok), or
  `[false, CheckedError<E>, undefined]` if this is an [Err](../wiki/index.TypeAlias.Err).
- Never throws, offering a safe way to inspect the result’s state with
  explicit success indication.

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

expect(x.try()).toEqual([true, undefined, 42]);
expect(y.try()).toEqual([false, expect.objectContaining({ expected: "failure" }), undefined]);
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

#### Returns

readonly \[`false`, [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>, `undefined`\]

***

### unwrap()

> **unwrap**(`this`): `T`

Defined in: [packages/std/src/result/interface.ts:803](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L803)

Retrieves the value if this result is an [Ok](../wiki/index.TypeAlias.Ok), or throws
a [ResultError](../wiki/index.Class.ResultError) if it’s an [Err](../wiki/index.TypeAlias.Err).

## Throws
- [ResultError](../wiki/index.Class.ResultError) if this result is an [Err](../wiki/index.TypeAlias.Err)

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

expect(x.unwrap()).toBe(42);
expect(() => y.unwrap()).toThrow(ResultError);
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

#### Returns

`T`

***

### unwrapErr()

> **unwrapErr**(`this`): [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>

Defined in: [packages/std/src/result/interface.ts:821](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L821)

Retrieves the [CheckedError](../wiki/index.TypeAlias.CheckedError) if this result is an [Err](../wiki/index.TypeAlias.Err), or
throws a [ResultError](../wiki/index.Class.ResultError) if it’s an [Ok](../wiki/index.TypeAlias.Ok).

## Throws
- [ResultError](../wiki/index.Class.ResultError) if this result is an [Ok](../wiki/index.TypeAlias.Ok)

### Example
```ts
const x = ok<number, string>(42);
const y = err<number, string>("failure");

expect(() => x.unwrapErr()).toThrow(ResultError);
expect(y.unwrapErr().expected).toBe("failure");
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

#### Returns

[`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<`E`\>

***

### unwrapOr()

> **unwrapOr**(`this`, `def`): `T`

Defined in: [packages/std/src/result/interface.ts:835](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L835)

Returns the contained value if [Ok](../wiki/index.TypeAlias.Ok), or `def` if [Err](../wiki/index.TypeAlias.Err).

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.unwrapOr(0)).toBe(2);
expect(y.unwrapOr(0)).toBe(0);
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### def

[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>

#### Returns

`T`

***

### unwrapOrElse()

> **unwrapOrElse**(`this`, `mkDef`): `T`

Defined in: [packages/std/src/result/interface.ts:855](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L855)

Returns the contained value if [Ok](../wiki/index.TypeAlias.Ok), or the result of `mkDef`
if [Err](../wiki/index.TypeAlias.Err).

## Throws
- [ResultError](../wiki/index.Class.ResultError) if `mkDef` throws, with the original error set as
  [ResultError.reason](../wiki/index.Class.OptionError#reason).

### Example
```ts
const x = ok<number, string>(2);
const y = err<number, string>("failure");

expect(x.unwrapOrElse(() => 0)).toBe(2);
expect(y.unwrapOrElse(() => 0)).toBe(0);
expect(() => y.unwrapOrElse(() => { throw new Error("boom") })).toThrow(ResultError);
```

#### Parameters

##### this

[`SettledResult`](../wiki/index.TypeAlias.SettledResult)\<`T`, `E`\>

##### mkDef

() => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>

#### Returns

`T`
