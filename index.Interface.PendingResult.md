[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / PendingResult

# Interface: PendingResult\<T, E\>

Defined in: [packages/std/src/result/interface.ts:867](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L867)

Interface defining an asynchronous [Result](../wiki/index.TypeAlias.Result) that wraps a `Promise`
resolving to a [Result](../wiki/index.TypeAlias.Result).

Extends [Result](../wiki/index.TypeAlias.Result) functionality for pending states, with methods mirroring
their synchronous counterparts but returning PendingResult or `Promise`
for async operations. Rejections typically resolve to [Err](../wiki/index.TypeAlias.Err) unless otherwise
specified.

## Extends

- `PromiseLike`\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>\>.[`Recoverable`](../wiki/index.Interface.Recoverable)\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>\>

## Type Parameters

### T

`T`

### E

`E`

## Methods

### and()

> **and**\<`U`\>(`x`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:887](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L887)

Returns a PendingResult that resolves to [Err](../wiki/index.TypeAlias.Err) if this result
resolves to [Err](../wiki/index.TypeAlias.Err), otherwise returns a PendingResult with `x`.

This is the asynchronous version of [and](../wiki/index.Interface.Resultant#and).

### Example
```ts
const x = ok<number, string>(1).toPending();
const y = ok<number, string>(2);
const z = err<number, string>("failure").toPending();

expect(await x.and(y)).toStrictEqual(ok(2));
expect(await x.and(z)).toStrictEqual(err("failure"));
expect(await z.and(x)).toStrictEqual(err("failure"));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### x

[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>\>

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

***

### andThen()

> **andThen**\<`U`\>(`f`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:908](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L908)

Returns a PendingResult that resolves to [Err](../wiki/index.TypeAlias.Err) if this result
resolves to [Err](../wiki/index.TypeAlias.Err), otherwise applies `f` to the resolved [Ok](../wiki/index.TypeAlias.Ok)
value and returns its result.

This is the asynchronous version of [andThen](../wiki/index.Interface.Resultant#andthen).

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.andThen(n => ok(n * 2))).toStrictEqual(ok(4));
expect(await x.andThen(_ => err("oops"))).toStrictEqual(err("oops"));
expect(await y.andThen(n => err("oops"))).toStrictEqual(err("failure"));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>\>

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

***

### catch()

> **catch**\<`R`\>(`onrejected`?): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\> \| `R`\>

Defined in: [packages/std/src/types.ts:133](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/types.ts#L133)

#### Type Parameters

##### R

`R` = `never`

#### Parameters

##### onrejected?

(`reason`) => `R` \| `PromiseLike`\<`R`\>

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\> \| `R`\>

#### Inherited from

[`Recoverable`](../wiki/index.Interface.Recoverable).[`catch`](../wiki/index.Interface.Recoverable#catch)

***

### check()

> **check**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<readonly \[`boolean`, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\> \| [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>\]\>

Defined in: [packages/std/src/result/interface.ts:932](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L932)

Inspects this PendingResult’s state, returning a promise of
a tuple with a success flag and either the value or error.

This is the asynchronous version of [check](../wiki/index.Interface.Resultant#check).

### Notes
- Resolves to `[true, Awaited<T>]` if this is an [Ok](../wiki/index.TypeAlias.Ok), or to
  `[false, CheckedError<Awaited<E>>]` if this is an [Err](../wiki/index.TypeAlias.Err).
- Never rejects, providing a safe way to await the result’s state.

### Example
```ts
const x = ok<number, string>(42).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.check()).toEqual([true, 42]);
expect(await y.check()).toEqual([false, expect.objectContaining({ expected: "failure" })]);
```

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<readonly \[`boolean`, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\> \| [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>\]\>

***

### err()

> **err**(): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:954](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L954)

Converts this PendingResult to a [PendingOption\\<E\>](../wiki/index.Interface.PendingOption)
containing the awaited error, if present.

Returns a [PendingOption](../wiki/index.Interface.PendingOption) that resolves to [Some](../wiki/index.TypeAlias.Some) with the error
value if this resolves to an [Err](../wiki/index.TypeAlias.Err) with [ExpectedError](../wiki/index.TypeAlias.ExpectedError),
or to [None](../wiki/index.TypeAlias.None) if this resolves to an [Ok](../wiki/index.TypeAlias.Ok) or [Err](../wiki/index.TypeAlias.Err) with
[UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

This is the asynchronous version of [err](../wiki/index.Interface.Resultant#err).

### Example
```ts
const x = ok<number, string>(1).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.err()).toStrictEqual(none());
expect(await y.err()).toStrictEqual(some("failure"));
```

#### Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

***

### flatten()

> **flatten**\<`U`, `F`\>(`this`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:978](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L978)

Flattens a nested PendingResult into a single pending result,
resolving any inner [Result](../wiki/index.TypeAlias.Result) or PendingResult to its final state.

This is the asynchronous version of [flatten](../wiki/index.Interface.Resultant#flatten).

### Notes
- Handles cases like `PendingResult<Result<T, E>, E>` or
  `PendingResult<PendingResult<T, E>, E>`, resolving to
  `PendingResult<Awaited<T>, Awaited<E>>`.

### Example
```ts
const x = ok(ok(6)).toPending();
const y = ok(err<number, string>("oops")).toPending();
const z = err<string, string>("outer").toPending();

expect(await x.flatten()).toStrictEqual(ok(6));
expect(await y.flatten()).toStrictEqual(err("oops"));
expect(await z.flatten()).toStrictEqual(err("outer"));
```

#### Type Parameters

##### U

`U`

##### F

`F`

#### Parameters

##### this

`PendingResult`\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>, `F`\> | `PendingResult`\<`PendingResult`\<`U`, `F`\>, `F`\> | `PendingResult`\<`PromiseLike`\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>, `F`\>

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### inspect()

> **inspect**(`f`): `PendingResult`\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:1009](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1009)

Calls `f` with the value if this pending result resolves to an [Ok](../wiki/index.TypeAlias.Ok),
then returns a new pending result with the original state.

This is the asynchronous version of [inspect](../wiki/index.Interface.Resultant#inspect).

### Notes
- Returns a new PendingResult instance, not the original reference.
- If `f` throws or returns a `Promise` that rejects, the error is ignored,
  and the returned promise still resolves to the original state.

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();
let sideEffect = 0;

expect(await x.inspect(n => (sideEffect = n))).toStrictEqual(ok(2));
expect(await x.inspect(_ => { throw new Error() })).toStrictEqual(ok(2));
expect(sideEffect).toBe(2);
expect(await y.inspect(n => (sideEffect = n))).toStrictEqual(err("failure"));
expect(sideEffect).toBe(2); // Unchanged
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

`PendingResult`\<`T`, `E`\>

***

### inspectErr()

> **inspectErr**(`f`): `PendingResult`\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:1036](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1036)

Calls `f` with the error if this pending result resolves to an [Err](../wiki/index.TypeAlias.Err),
then returns a new pending result with the original state.

This is the asynchronous version of [inspectErr](../wiki/index.Interface.Resultant#inspecterr).

### Notes
- Returns a new PendingResult instance, not the original reference.
- If `f` throws or returns a `Promise` that rejects, the error is ignored,
  and the returned promise still resolves to the original state.

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();
let sideEffect = 0;

expect(await x.inspectErr(n => (sideEffect = n))).toStrictEqual(ok(2));
expect(await x.inspectErr(_ => { throw new Error() })).toStrictEqual(ok(2));
expect(sideEffect).toBe(0);
expect(await y.inspectErr(n => (sideEffect = n))).toStrictEqual(err("failure"));
expect(await y.inspectErr(_ => { throw new Error() })).toStrictEqual(err("failure"));
expect(sideEffect).toBe(2);
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

`PendingResult`\<`T`, `E`\>

***

### iter()

> **iter**(): `AsyncIterableIterator`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, `void`\>

Defined in: [packages/std/src/result/interface.ts:1069](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1069)

Returns an async iterator over this pending result’s value, yielding it if
it resolves to [Ok](../wiki/index.TypeAlias.Ok) or nothing if it resolves to [Err](../wiki/index.TypeAlias.Err).

### Notes
- Yields exactly one item for a resolved [Ok](../wiki/index.TypeAlias.Ok), or zero items
  for a resolved [Err](../wiki/index.TypeAlias.Err).
- Compatible with `for await...of` loops and async spread operators (with caution).
- Ignores the error value in [Err](../wiki/index.TypeAlias.Err) cases, focusing only on the success case.

### Example
```ts
const x = ok<number, string>(42).toPending();
const y = err<number, string>("failure").toPending();

const iterX = x.iter();
expect(await iterX.next()).toEqual({ value: 42, done: false });
expect(await iterX.next()).toEqual({ done: true });

const iterY = y.iter();
expect(await iterY.next()).toEqual({ done: true });

async function collect(iter) {
  const result = [];
  for await (const val of iter) result.push(val);
  return result;
}
expect(await collect(x.iter())).toEqual([42]);
expect(await collect(y.iter())).toEqual([]);
```

#### Returns

`AsyncIterableIterator`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, `void`\>

***

### map()

> **map**\<`U`\>(`f`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

Defined in: [packages/std/src/result/interface.ts:1091](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1091)

Maps the resolved value with `f`, returning a PendingResult with
the result if [Ok](../wiki/index.TypeAlias.Ok), or the original [Err](../wiki/index.TypeAlias.Err) if [Err](../wiki/index.TypeAlias.Err).

This is the asynchronous version of [map](../wiki/index.Interface.Resultant#map).

### Notes
- If `f` throws or returns a rejected promise, returns a PendingResult
  with an [Err](../wiki/index.TypeAlias.Err) containing an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.map(n => n * 2)).toStrictEqual(ok(4));
expect(await x.map(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
expect(await y.map(n => n * 2)).toStrictEqual(err("failure"));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => `U`

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>

***

### mapAll()

> **mapAll**\<`U`, `F`\>(`f`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:1123](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1123)

Maps this pending result by applying a callback to its full state,
executing the callback for both [Ok](../wiki/index.TypeAlias.Ok) and [Err](../wiki/index.TypeAlias.Err), returning
a new PendingResult.

Unlike [andThen](../wiki/#andthen), which only invokes the callback for [Ok](../wiki/index.TypeAlias.Ok),
this method always calls `f`, passing the entire [Result](../wiki/index.TypeAlias.Result) as its argument.

This is the asynchronous version of [mapAll](../wiki/index.Interface.Resultant#mapall).

### Notes
- If `f` throws or returns a `Promise` that rejects, the newly created
  PendingResult will resolve to an [Err](../wiki/index.TypeAlias.Err) with
  an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

### Example
```ts
const okRes = ok<number, string>(42).toPending();
const errRes = err<number, string>("failure").toPending();

const okMapped = okRes.mapAll(res => Promise.resolve(ok(res.unwrapOr(0) + 1)));
expect(await okMapped).toStrictEqual(ok(43));

const errMapped = errRes.mapAll(res => Promise.resolve(ok(res.unwrapOr(0) + 1)));
expect(await errMapped).toStrictEqual(ok(1));

const throwMapped = okRes.mapAll(() => { throw new Error("boom") });
expect(await throwMapped.unwrapErr().unexpected).toBeDefined();
```

#### Type Parameters

##### U

`U`

##### F

`F`

#### Parameters

##### f

(`x`) => [`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### mapErr()

> **mapErr**\<`F`\>(`f`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:1149](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1149)

Transforms this pending result by applying `f` to the error if it resolves
to an [Err](../wiki/index.TypeAlias.Err) with an expected error, or preserves the [Ok](../wiki/index.TypeAlias.Ok) unchanged.

This is the asynchronous version of [mapErr](../wiki/index.Interface.Resultant#maperr).

### Notes
- If `f` throws or returns a rejected promise, returns a PendingResult
  with an [Err](../wiki/index.TypeAlias.Err) containing an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).
- If this resolves to an [Err](../wiki/index.TypeAlias.Err) with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError), `f`
  is not called, and the original error is preserved.

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.mapErr(e => e.length)).toStrictEqual(ok(2));
expect(await y.mapErr(e => e.length)).toStrictEqual(err(7));
expect(await y.mapErr(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
```

#### Type Parameters

##### F

`F`

#### Parameters

##### f

(`x`) => `F`

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### match()

> **match**\<`U`, `F`\>(`f`, `g`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\> \| [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:1176](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1176)

Matches this PendingResult, returning a promise of `f` applied to
the value if it resolves to an [Ok](../wiki/index.TypeAlias.Ok), or `g` applied to the error if
it resolves to an [Err](../wiki/index.TypeAlias.Err).

This is the asynchronous version of [match](../wiki/index.Interface.Resultant#match).

## Rejects
- With [ResultError](../wiki/index.Class.ResultError) if `f` or `g` throws an exception or rejects,
  original error will be set as [OptionError.reason](../wiki/index.Class.OptionError#reason).

### Notes
- If `f` or `g` throws or returns a rejected `Promise`, the returned promise
  rejects with the original error. In this case the caller is responsible
  for handling the rejection.

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.match(n => n * 2, () => 0)).toBe(4);
expect(await y.match(n => n * 2, e => e.expected.length)).toBe(7);
```

#### Type Parameters

##### U

`U`

##### F

`F` = `U`

#### Parameters

##### f

(`x`) => `U`

##### g

(`e`) => `F`

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\> \| [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### or()

> **or**\<`F`\>(`x`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:1204](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1204)

Returns this pending result if it resolves to an [Ok](../wiki/index.TypeAlias.Ok),
otherwise returns `x`.

This is the asynchronous version of [or](../wiki/index.Interface.Resultant#or).

### Notes
- If this result resolves to an [Err](../wiki/index.TypeAlias.Err) and `x` is a `Promise` that
  rejects, the resulting PendingResult resolves to an [Err](../wiki/index.TypeAlias.Err)
  with an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.or(ok(3))).toStrictEqual(ok(2));
expect(await x.or(err("another one"))).toStrictEqual(ok(2));
expect(await y.or(ok(3))).toStrictEqual(ok(3));
expect(await y.or(err("another one"))).toStrictEqual(err("failure"));
expect(await y.or(Promise.reject(new Error("boom"))).unwrapErr().unexpected).toBeDefined();
```

#### Type Parameters

##### F

`F`

#### Parameters

##### x

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>\>

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### orElse()

> **orElse**\<`F`\>(`f`): `PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/result/interface.ts:1230](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1230)

Returns this PendingResult if it resolves to [Ok](../wiki/index.TypeAlias.Ok), otherwise
returns a PendingResult with the result of `f`.

This is the asynchronous version of [orElse](../wiki/index.Interface.Resultant#orelse).

### Notes
- If `f` throws or returns a rejected promise, the resulting
  PendingResult resolves to an [Err](../wiki/index.TypeAlias.Err) with
  an [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

### Example
```ts
const x = ok<number, string>(2).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.orElse(() => ok(3))).toStrictEqual(ok(2));
expect(await y.orElse(() => Promise.resolve(ok(3)))).toStrictEqual(ok(3));
expect(await y.orElse(() => { throw new Error("boom") }).unwrapErr().unexpected).toBeDefined();
expect(await y.orElse(() => err("another one"))).toStrictEqual(err("another one"));
```

#### Type Parameters

##### F

`F`

#### Parameters

##### f

() => [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `F`\>\>

#### Returns

`PendingResult`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### tap()

> **tap**(`f`): `PendingResult`\<`T`, `E`\>

Defined in: [packages/std/src/result/interface.ts:1256](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1256)

Executes `f` with the resolved result, then returns a new PendingResult
unchanged.

This is the asynchronous version of [tap](../wiki/index.Interface.Resultant#tap).

### Notes
- If `f` throws or rejects, the error is ignored
- If `f` returns a promise, the promise is not awaited before returning

### Example
```ts
const x = pendingResult(ok<number, string>(42));
const y = pendingResult(err<number, string>("failure"));
let log = "";

expect(await x.tap(res => (log = res.toString()))).toStrictEqual(ok(42));
expect(log).toBe("Ok { 42 }");
expect(await y.tap(res => (log = res.toString()))).toStrictEqual(err("failure"));
expect(log).toBe("Err { 'failure' }");
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

`PendingResult`\<`T`, `E`\>

***

### then()

> **then**\<`TResult1`, `TResult2`\>(`onfulfilled`?, `onrejected`?): `PromiseLike`\<`TResult1` \| `TResult2`\>

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1537

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type Parameters

##### TResult1

`TResult1` = [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

##### TResult2

`TResult2` = `never`

#### Parameters

##### onfulfilled?

The callback to execute when the Promise is resolved.

`null` | (`value`) => `TResult1` \| `PromiseLike`\<`TResult1`\>

##### onrejected?

The callback to execute when the Promise is rejected.

`null` | (`reason`) => `TResult2` \| `PromiseLike`\<`TResult2`\>

#### Returns

`PromiseLike`\<`TResult1` \| `TResult2`\>

A Promise for the completion of which ever callback is executed.

#### Inherited from

`PromiseLike.then`

***

### transpose()

> **transpose**\<`U`, `F`\>(`this`): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>

Defined in: [packages/std/src/result/interface.ts:1275](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1275)

Transposes a PendingResult of an [Option](../wiki/index.TypeAlias.Option) into
a [PendingOption](../wiki/index.Interface.PendingOption) containing a [Result](../wiki/index.TypeAlias.Result).

This is the asynchronous version of [transpose](../wiki/index.Interface.Resultant#transpose).

### Example
```ts
const x = pendingOption(some(ok(2)));
const y = pendingOption(some(err("error")));
const z = pendingOption(none<Result<number, string>>());

expect(await x.transpose()).toStrictEqual(ok(some(2)));
expect(await y.transpose()).toStrictEqual(err("error"));
expect(await z.transpose()).toStrictEqual(ok(none()));
```

#### Type Parameters

##### U

`U`

##### F

`F`

#### Parameters

##### this

`PendingResult`\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>, `F`\>

#### Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `F`\>\>

***

### try()

> **try**(): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<readonly \[`boolean`, `undefined` \| [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>, `undefined` \| [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\]\>

Defined in: [packages/std/src/result/interface.ts:1303](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L1303)

Extracts this PendingResult’s state, returning a promise of a tuple
with a success flag, error, and value.

Inspired by the [Try Operator](https://github.com/arthurfiorette/proposal-try-operator)
proposal.

This is the asynchronous version of [try](../wiki/index.Interface.Resultant#try).

### Notes
- Resolves to `[true, undefined, Awaited<T>]` if this is an [Ok](../wiki/index.TypeAlias.Ok), or
  `[false, CheckedError<Awaited<E>>, undefined]` if this is an [Err](../wiki/index.TypeAlias.Err).
- Never rejects, offering a safe way to await the result’s state with
  explicit success indication.

### Example
```ts
const x = ok<number, string>(42).toPending();
const y = err<number, string>("failure").toPending();

expect(await x.try()).toEqual([true, undefined, 42]);
expect(await y.try()).toEqual([false, expect.objectContaining({ expected: "failure" }), undefined]);
```

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<readonly \[`boolean`, `undefined` \| [`CheckedError`](../wiki/index.TypeAlias.CheckedError)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>\>, `undefined` \| [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\]\>
