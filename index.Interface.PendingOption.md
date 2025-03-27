[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / PendingOption

# Interface: PendingOption\<T\>

Defined in: [packages/std/src/option/interface.ts:853](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L853)

Interface defining an asynchronous [Option](../wiki/index.TypeAlias.Option) that wraps a `Promise`
resolving to an [Option](../wiki/index.TypeAlias.Option).

Extends [Option](../wiki/index.TypeAlias.Option) functionality for pending states, with methods mirroring
their synchronous counterparts but returning PendingOption or `Promise`
for async operations. Rejections typically resolve to [None](../wiki/index.TypeAlias.None) unless otherwise
specified.

## Extends

- `PromiseLike`\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\>.[`Recoverable`](../wiki/index.Interface.Recoverable)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\>

## Type Parameters

### T

`T`

## Methods

### and()

> **and**\<`U`\>(`x`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

Defined in: [packages/std/src/option/interface.ts:878](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L878)

Returns a PendingOption with [None](../wiki/index.TypeAlias.None) if this option resolves to
[None](../wiki/index.TypeAlias.None), otherwise returns a PendingOption with `x`.

This is the asynchronous version of [and](../wiki/index.Interface.Optional#and).

### Notes
- *Default*: If `x` is a `Promise` and rejects, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.and(some(3))).toStrictEqual(some(3));
expect(await x.and(Promise.resolve(some(3)))).toStrictEqual(some(3));
expect(await x.and(none())).toStrictEqual(none());
expect(await x.and(Promise.resolve(none()))).toStrictEqual(none());
expect(await y.and(some(3))).toStrictEqual(none());
expect(await y.and(Promise.resolve(none()))).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### x

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

***

### andThen()

> **andThen**\<`U`\>(`f`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

Defined in: [packages/std/src/option/interface.ts:900](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L900)

Returns a PendingOption with [None](../wiki/index.TypeAlias.None) if this [Option](../wiki/index.TypeAlias.Option) resolves
to [None](../wiki/index.TypeAlias.None), otherwise applies `f` to the resolved value and returns the result.

This is the asynchronous version of [andThen](../wiki/index.Interface.Optional#andthen).

### Notes
- *Default*: If `f` rejects or throws, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.andThen(n => some(n * 2))).toStrictEqual(some(4));
expect(await x.andThen(n => Promise.resolve(some(n * 2)))).toStrictEqual(some(4));
expect(await x.andThen(_ => none())).toStrictEqual(none());
expect(await y.andThen(n => some(n * 2))).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Option`](../wiki/index.TypeAlias.Option)\<`U`\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

***

### catch()

> **catch**\<`R`\>(`onrejected`?): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\> \| `R`\>

Defined in: [packages/std/src/types.ts:133](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/types.ts#L133)

#### Type Parameters

##### R

`R` = `never`

#### Parameters

##### onrejected?

(`reason`) => `R` \| `PromiseLike`\<`R`\>

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\> \| `R`\>

#### Inherited from

[`Recoverable`](../wiki/index.Interface.Recoverable).[`catch`](../wiki/index.Interface.Recoverable#catch)

***

### filter()

> **filter**(`f`): `PendingOption`\<`T`\>

Defined in: [packages/std/src/option/interface.ts:925](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L925)

Returns a PendingOption with [None](../wiki/index.TypeAlias.None) if this option resolves to
[None](../wiki/index.TypeAlias.None), otherwise calls `f` with the resolved value and returns
a PendingOption with the original value if `f` resolves to `true`,
or [None](../wiki/index.TypeAlias.None) otherwise.

This is the asynchronous version of [filter](../wiki/index.Interface.Optional#filter).

### Notes
- *Default*: If `f` rejects or throws, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.filter(n => n > 0)).toStrictEqual(some(2));
expect(await x.filter(n => Promise.resolve(n < 0))).toStrictEqual(none());
expect(await y.filter(n => true)).toStrictEqual(none());
```

#### Parameters

##### f

(`x`) => `boolean` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`boolean`\>

#### Returns

`PendingOption`\<`T`\>

***

### flatten()

> **flatten**\<`U`\>(`this`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

Defined in: [packages/std/src/option/interface.ts:949](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L949)

Flattens a PendingOption of a PendingOption or [Option](../wiki/index.TypeAlias.Option),
resolving nested pending states.

This is the asynchronous version of [flatten](../wiki/index.Interface.Optional#flatten).

### Notes
- *Default*: If inner [Option](../wiki/index.TypeAlias.Option) is wrapped in a `Promise` and rejects,
flattened PendingOption with [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const option1: PendingOption<Option<number>> = getPendingOption();
option1.flatten(); // PendingOption<number>

const option2: PendingOption<PendingOption<number>> = getPendingOption();
option2.flatten(); // PendingOption<number>

const option3: PendingOption<PendingOption<PendingOption<number>>> = getPendingOption();
option3.flatten(); // PendingOption<Option<number>>
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

`PendingOption`\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\> | `PendingOption`\<`PendingOption`\<`U`\>\> | `PendingOption`\<`PromiseLike`\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

***

### inspect()

> **inspect**(`f`): `PendingOption`\<`T`\>

Defined in: [packages/std/src/option/interface.ts:979](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L979)

Calls `f` with the resolved value if this option is [Some](../wiki/index.TypeAlias.Some), then returns this
PendingOption unchanged. Useful for side effects.

This is the asynchronous version of [inspect](../wiki/index.Interface.Optional#inspect).

### Notes
- Returns a new PendingOption instance with the same value as the original,
  rather than the exact same reference. The returned option is a distinct object,
  preserving the original value.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());
let sideEffect = 0;

expect(await x.inspect(n => (sideEffect = n))).toStrictEqual(some(2));
expect(sideEffect).toBe(2);
expect(await y.inspect(n => (sideEffect = n))).toStrictEqual(none());
expect(sideEffect).toBe(2); // Unchanged
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

`PendingOption`\<`T`\>

***

### iter()

> **iter**(): `AsyncIterableIterator`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>, `void`\>

Defined in: [packages/std/src/option/interface.ts:1011](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1011)

Returns an async iterator over this pending option’s value, yielding it if
it resolves to [Some](../wiki/index.TypeAlias.Some) or nothing if it resolves to [None](../wiki/index.TypeAlias.None).

### Notes
- Yields exactly one item for a resolved [Some](../wiki/index.TypeAlias.Some), or zero items for
  a resolved [None](../wiki/index.TypeAlias.None).
- Compatible with `for await...of` loops and async spread operators (with caution).

### Example
```ts
const x = some(42).toPending();
const y = none<number>().toPending();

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

> **map**\<`U`\>(`f`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

Defined in: [packages/std/src/option/interface.ts:1032](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1032)

Maps the resolved value with `f`, returning a PendingOption with the
result if [Some](../wiki/index.TypeAlias.Some), or [None](../wiki/index.TypeAlias.None) if [None](../wiki/index.TypeAlias.None).

This is the async version of [map](../wiki/index.Interface.Optional#map).

### Notes
- If `f` throws or rejects, returns [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.map(n => n * 2)).toStrictEqual(some(4));
expect(await x.map(n => Promise.resolve(n * 2))).toStrictEqual(some(4));
expect(await y.map(n => n * 2)).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => `U`

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

***

### mapAll()

> **mapAll**\<`U`\>(`f`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

Defined in: [packages/std/src/option/interface.ts:1057](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1057)

Maps this option by applying a callback to its full state, executing the
callback for both [Some](../wiki/index.TypeAlias.Some) and [None](../wiki/index.TypeAlias.None), returning a new PendingOption.

Unlike [andThen](../wiki/#andthen), which only invokes the callback for [Some](../wiki/index.TypeAlias.Some),
this method always calls `f`, passing the entire [Option](../wiki/index.TypeAlias.Option) as its argument.

### Notes
- *Default*: If `f` throws or returns a `Promise` that rejects, the newly
  created PendingOption will resolve to a [None](../wiki/index.TypeAlias.None).

### Example
```ts
const someOpt = pendingOption(some(42));
const noneOpt = pendingOption(none<number>());

const someMapped = someOpt.mapAll(opt => Promise.resolve(some(opt.unwrapOr(0))));
expect(await someMapped).toStrictEqual(some(42));

const noneMapped = noneOpt.mapAll(opt => Promise.resolve(some(opt.unwrapOr(0) + 1)));
expect(await noneMapped).toStrictEqual(some(1));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Option`](../wiki/index.TypeAlias.Option)\<`U`\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

***

### match()

> **match**\<`U`, `F`\>(`f`, `g`): [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\> \| [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

Defined in: [packages/std/src/option/interface.ts:1086](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1086)

Matches the resolved option, returning `f` applied to the value if [Some](../wiki/index.TypeAlias.Some),
or `g` if [None](../wiki/index.TypeAlias.None). Returns a `Promise` with the result.

This is the asynchronous version of [match](../wiki/index.Interface.Optional#match).

## Rejects
- With [OptionError](../wiki/index.Class.OptionError) if `f` or `g` throws an exception or rejects,
  original error will be set as [OptionError.reason](../wiki/index.Class.OptionError#reason).

### Notes
- If `f` or `g` throws or returns a rejected `Promise`, the returned promise
  rejects with the original error. In this case the caller is responsible
  for handling the rejection.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.match(n => n * 2, () => 0)).toBe(4);
expect(await y.match(n => n * 2, () => 0)).toBe(0);
await expect(y.match(n => n * 2, () => { throw new Error() })).rejects.toThrow(OptionError);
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

() => `F`

#### Returns

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\> \| [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>\>

***

### okOr()

> **okOr**\<`E`\>(`y`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<`T`, `E`\>

Defined in: [packages/std/src/option/interface.ts:1104](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1104)

Converts to a [PendingResult](../wiki/index.Interface.PendingResult), using `y` as the error value if this
PendingOption resolves to [None](../wiki/index.TypeAlias.None).

This is the asynchronous version of [okOr](../wiki/index.Interface.Optional#okor),
check it for more details.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.okOr("error")).toStrictEqual(ok(2));
expect(await y.okOr("error")).toStrictEqual(err("error"));
```

#### Type Parameters

##### E

`E`

#### Parameters

##### y

[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>

#### Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<`T`, `E`\>

***

### okOrElse()

> **okOrElse**\<`E`\>(`mkErr`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<`T`, `E`\>

Defined in: [packages/std/src/option/interface.ts:1121](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1121)

Converts to a [PendingResult](../wiki/index.Interface.PendingResult), using the result of `mkErr`
as the error value if this resolves to [None](../wiki/index.TypeAlias.None).

This is the asynchronous version of [okOrElse](../wiki/index.Interface.Optional#okorelse).

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.okOrElse(() => "error")).toStrictEqual(ok(2));
expect(await y.okOrElse(() => Promise.resolve("error"))).toStrictEqual(err("error"));
```

#### Type Parameters

##### E

`E`

#### Parameters

##### mkErr

() => `E` \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<`E`\>

#### Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<`T`, `E`\>

***

### or()

> **or**(`x`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:1143](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1143)

Returns this PendingOption if it resolves to [Some](../wiki/index.TypeAlias.Some), otherwise
returns a PendingOption with `x`.

This is the asynchronous version of [or](../wiki/index.Interface.Optional#or).

### Notes
- *Default*: If `x` is a `Promise` that rejects, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.or(some(3))).toStrictEqual(some(2));
expect(await x.or(Promise.resolve(none()))).toStrictEqual(some(2));
expect(await y.or(some(3))).toStrictEqual(some(3));
expect(await y.or(Promise.resolve(none()))).toStrictEqual(none());
```

#### Parameters

##### x

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

***

### orElse()

> **orElse**(`f`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:1164](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1164)

Returns this PendingOption if it resolves to [Some](../wiki/index.TypeAlias.Some), otherwise
returns a PendingOption with the result of `f`.

This is the asynchronous version of [orElse](../wiki/index.Interface.Optional#orelse).

### Notes
- *Default*: If `f` throws or rejects, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.orElse(() => some(3))).toStrictEqual(some(2));
expect(await y.orElse(() => Promise.resolve(some(3)))).toStrictEqual(some(3));
expect(await y.orElse(() => none())).toStrictEqual(none());
```

#### Parameters

##### f

() => [`Option`](../wiki/index.TypeAlias.Option)\<`T`\> \| [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

***

### tap()

> **tap**(`f`): `PendingOption`\<`T`\>

Defined in: [packages/std/src/option/interface.ts:1188](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1188)

Executes `f` with the resolved option, then returns a new PendingOption
unchanged.

This is the asynchronous version of [tap](../wiki/index.Interface.Optional#tap).

### Notes
- If `f` throws or rejects, the error is ignored.
- If `f` returns a promise, the promise is not awaited before returning.

### Example
```ts
const x = pendingOption(some(42));
const y = pendingOption(none<number>());
let log = "";

expect(await x.tap(opt => (log = opt.toString()))).toStrictEqual(some(42));
expect(log).toBe("Some { 42 }");
expect(await y.tap(opt => (log = opt.toString()))).toStrictEqual(none());
expect(log).toBe("None");
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

`PendingOption`\<`T`\>

***

### then()

> **then**\<`TResult1`, `TResult2`\>(`onfulfilled`?, `onrejected`?): `PromiseLike`\<`TResult1` \| `TResult2`\>

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1537

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type Parameters

##### TResult1

`TResult1` = [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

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

> **transpose**\<`U`, `E`\>(`this`): [`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>, `E`\>

Defined in: [packages/std/src/option/interface.ts:1207](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1207)

Transposes a PendingOption of a [Result](../wiki/index.TypeAlias.Result) into a [PendingResult](../wiki/index.Interface.PendingResult)
containing an [Option](../wiki/index.TypeAlias.Option).

This is the asynchronous version of [transpose](../wiki/index.Interface.Optional#transpose).

### Example
```ts
const x = pendingOption(none<Result<number, string>>());
const y = pendingOption(some<Result<number, string>>(ok(2)));
const z = pendingOption(some<Result<number, string>>(err("error")));

expect(await x.transpose()).toStrictEqual(ok(none()));
expect(await y.transpose()).toStrictEqual(ok(some(2)));
expect(await z.transpose()).toStrictEqual(err("error"));
```

#### Type Parameters

##### U

`U`

##### E

`E`

#### Parameters

##### this

`PendingOption`\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>\>

#### Returns

[`PendingResult`](../wiki/index.Interface.PendingResult)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>, `E`\>

***

### xor()

> **xor**(`y`): `PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:1232](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L1232)

Returns a PendingOption with [Some](../wiki/index.TypeAlias.Some) if exactly one of this option or
`y` resolves to [Some](../wiki/index.TypeAlias.Some), otherwise returns a PendingOption with
[None](../wiki/index.TypeAlias.None).

This is the asynchronous version of [xor](../wiki/index.Interface.Optional#xor).

### Notes
- *Default*: If `y` is a `Promise` that rejects, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = pendingOption(some(2));
const y = pendingOption(none<number>());

expect(await x.xor(some(3))).toStrictEqual(none());
expect(await x.xor(Promise.resolve(none()))).toStrictEqual(some(2));
expect(await y.xor(some(3))).toStrictEqual(some(3));
expect(await y.xor(Promise.resolve(none()))).toStrictEqual(none());
```

#### Parameters

##### y

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\> | [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\>

#### Returns

`PendingOption`\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>
