[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / Optional

# Interface: Optional\<T\>

Defined in: [packages/std/src/option/interface.ts:58](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L58)

Interface defining the core functionality of an [Option](../wiki/index.TypeAlias.Option), inspired by Rust's
[Option](https://doc.rust-lang.org/std/option/enum.Option.html) type, with
additional methods tailored for TypeScript.

Represents a value that may or may not be present, offering a robust alternative to
`null` or `undefined`. It includes most Rust `Option` methods (e.g., `map`, `andThen`,
`unwrap`) for safe value handling, plus TypeScript-specific extensions like
[toPending](../wiki/#topending) and async variants of [and](../wiki/#and) with `Promise` support.

For methods accepting predicates (e.g., [orElse](../wiki/#orelse), [filter](../wiki/#filter), [map](../wiki/#map),
[andThen](../wiki/#andthen)), exceptions in the provided function result in [None](../wiki/index.TypeAlias.None), ensuring
predictable, type-safe behavior. If error handling is a concern, use [okOr](../wiki/#okor) or
[okOrElse](../wiki/#okorelse) to convert to a [Result](../wiki/index.TypeAlias.Result).

Implementations like [Some](../wiki/index.TypeAlias.Some) and [None](../wiki/index.TypeAlias.None) enable pattern matching,
transformations, and error handling in a type-safe way.

## Type Parameters

### T

`T`

## Methods

### and()

> **and**\<`U`\>(`x`): [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

Defined in: [packages/std/src/option/interface.ts:73](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L73)

Returns [None](../wiki/index.TypeAlias.None) if this option is [None](../wiki/index.TypeAlias.None), otherwise returns `x`.

### Example
```ts
const x = some(2);
const y = none();

expect(x.and(some(3))).toStrictEqual(some(3));
expect(x.and(none())).toStrictEqual(none());
expect(y.and(some(3))).toStrictEqual(none());
expect(y.and(none())).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### x

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

***

### andThen()

> **andThen**\<`U`\>(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

Defined in: [packages/std/src/option/interface.ts:93](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L93)

Applies `f` to the value if [Some](../wiki/index.TypeAlias.Some), returning its result; otherwise,
returns [None](../wiki/index.TypeAlias.None). Also known as `flatMap`.

### Notes
- *Default*: If `f` throws, returns [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.andThen(n => some(n * 2))).toStrictEqual(some(4));
expect(x.andThen(_ => { throw new Error() })).toStrictEqual(none());
expect(x.andThen(_ => none())).toStrictEqual(none());
expect(y.andThen(n => some(n * 2))).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

***

### clone()

> **clone**\<`U`\>(`this`): [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

Defined in: [packages/std/src/option/interface.ts:111](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L111)

Returns a clone of the [Option](../wiki/index.TypeAlias.Option).

Only available on [Option](../wiki/index.TypeAlias.Option)s with [Cloneable](../wiki/index.TypeAlias.Cloneable) values.

### Example
```ts
const x = some(1);
const y = some({ a: 1, clone: () => ({ a: 1 }) });

expect(x.clone()).toStrictEqual(some(1));
expect(x.clone()).not.toBe(x); // Different reference
expect(x.clone().unwrap()).toBe(1);
expect(y.clone()).toStrictEqual(some({ a: 1 }));
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

[`Option`](../wiki/index.TypeAlias.Option)\<[`Cloneable`](../wiki/index.TypeAlias.Cloneable)\<`U`\>\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

***

### copy()

> **copy**(): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:128](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L128)

Returns a **shallow** copy of the [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const value = { a: 1 };
const x = some(value);
const y = none<{ a: number }>();

expect(x.copy()).toStrictEqual(some({ a: 1 }));
expect(x.copy()).not.toBe(x); // Different option reference
expect(x.copy().unwrap()).toBe(value); // Same value reference
expect(y.copy()).toStrictEqual(none());
```

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### expect()

> **expect**(`this`, `msg`?): `T`

Defined in: [packages/std/src/option/interface.ts:147](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L147)

Returns the value if [Some](../wiki/index.TypeAlias.Some), or throws an [OptionError](../wiki/index.Class.OptionError) with `msg`
(or a default message) if [None](../wiki/index.TypeAlias.None).

## Throws
- [OptionError](../wiki/index.Class.OptionError) if this is [None](../wiki/index.TypeAlias.None)

### Example
```ts
const x = some(42);
const y = none<number>();

expect(x.expect("Missing value")).toBe(42);
expect(() => y.expect("Missing value")).toThrow("Missing value");
expect(() => y.expect()).toThrow("`Option.expect` - called on `None`");
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### msg?

`string`

#### Returns

`T`

***

### filter()

> **filter**(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:167](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L167)

Returns the option if [Some](../wiki/index.TypeAlias.Some) and `f` returns `true`, otherwise
returns [None](../wiki/index.TypeAlias.None).

### Notes
- *Default*: If `f` throws, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.filter(n => n > 0)).toStrictEqual(some(2));
expect(x.filter(n => n < 0)).toStrictEqual(none());
expect(x.filter(_ => { throw new Error() })).toStrictEqual(none());
expect(y.filter(n => n > 0)).toStrictEqual(none());
```

#### Parameters

##### f

(`x`) => `boolean`

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### flatten()

> **flatten**\<`U`\>(`this`): [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

Defined in: [packages/std/src/option/interface.ts:183](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L183)

Flattens an [Option](../wiki/index.TypeAlias.Option) of an [Option](../wiki/index.TypeAlias.Option) into a single [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const x: Option<Option<Option<number>>> = some(some(some(6)));
const y: Option<Option<number>> = x.flatten();
const z = none<Option<Option<number>>>();

expect(x.flatten()).toStrictEqual(some(some(6)));
expect(y.flatten()).toStrictEqual(some(6));
expect(z.flatten()).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

[`Option`](../wiki/index.TypeAlias.Option)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

***

### getOrInsert()

> **getOrInsert**(`this`, `x`): `T`

Defined in: [packages/std/src/option/interface.ts:205](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L205)

Returns the contained value if [Some](../wiki/index.TypeAlias.Some), or inserts and returns `x`
if [None](../wiki/index.TypeAlias.None).

See also [insert](../wiki/#insert) method, which updates the value even if the option
already contains [Some](../wiki/index.TypeAlias.Some).

### Notes
- *Mutation*: This method mutates the [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.getOrInsert(5)).toBe(2);
expect(y.getOrInsert(5)).toBe(5);
expect(y).toStrictEqual(some(5)); // y is mutated
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### x

`T`

#### Returns

`T`

***

### getOrInsertWith()

> **getOrInsertWith**(`this`, `f`): `T`

Defined in: [packages/std/src/option/interface.ts:232](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L232)

Returns the value if [Some](../wiki/index.TypeAlias.Some), or inserts and returns the result of `f`
if [None](../wiki/index.TypeAlias.None).

## Throws
- [OptionError](../wiki/index.Class.OptionError) if `f` throws, with the original error as
  [OptionError.reason](../wiki/index.Class.OptionError#reason)

### Notes
- *Mutation*: Mutates this option to [Some](../wiki/index.TypeAlias.Some) with `f`’s result if [None](../wiki/index.TypeAlias.None).
  If `f` throws, the option remains unchanged.

### Example
```ts
const x = some(2);
const y = none<number>();
const z = none<number>();

expect(x.getOrInsertWith(() => 5)).toBe(2);
expect(y.getOrInsertWith(() => 5)).toBe(5);
expect(y).toStrictEqual(some(5)); // Mutated
expect(() => z.getOrInsertWith(() => { throw new Error() })).toThrow(OptionError);
expect(z).toStrictEqual(none()); // Unchanged
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### f

() => `T`

#### Returns

`T`

***

### insert()

> **insert**(`this`, `x`): `T`

Defined in: [packages/std/src/option/interface.ts:254](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L254)

Inserts `x` into the option and returns it, overwriting any existing value.

See also [getOrInsert](../wiki/#getorinsert) method, which doesn’t update the value if the
option already contains [Some](../wiki/index.TypeAlias.Some).

### Notes
- *Mutation*: This method mutates the [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.insert(5)).toBe(5);
expect(x).toStrictEqual(some(5));
expect(y.insert(5)).toBe(5);
expect(y).toStrictEqual(some(5));
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### x

`T`

#### Returns

`T`

***

### inspect()

> **inspect**(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:277](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L277)

Calls `f` with the value if [Some](../wiki/index.TypeAlias.Some), then returns a copy of this option.

If `f` throws or returns a `Promise` that rejects, the error is ignored.

### Notes
- Returns a new [Option](../wiki/index.TypeAlias.Option) instance, not the original reference.

### Example
```ts
const x = some(2);
const y = none<number>();
let sideEffect = 0;

expect(x.inspect(n => (sideEffect = n))).toStrictEqual(some(2));
expect(x.inspect(_ => { throw new Error() })).toStrictEqual(some(2));
expect(sideEffect).toBe(2);
expect(y.inspect(n => (sideEffect = n))).toStrictEqual(none());
expect(sideEffect).toBe(2); // Unchanged
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### isNone()

> **isNone**(): `this is None<T>`

Defined in: [packages/std/src/option/interface.ts:291](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L291)

Returns `true` if the option is [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.isNone()).toBe(false);
expect(y.isNone()).toBe(true);
```

#### Returns

`this is None<T>`

***

### isNoneOr()

> **isNoneOr**(`f`): `boolean`

Defined in: [packages/std/src/option/interface.ts:310](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L310)

Returns `true` if the option is [None](../wiki/index.TypeAlias.None) or if `f` returns `true` for the contained value.

### Notes
- *Default*: If `f` throws, `false` is returned.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.isNoneOr(n => n > 0)).toBe(true);
expect(x.isNoneOr(_ => { throw new Error() })).toBe(false);
expect(x.isNoneOr(n => n < 0)).toBe(false);
expect(y.isNoneOr(n => n > 0)).toBe(true);
```

#### Parameters

##### f

(`x`) => `boolean`

#### Returns

`boolean`

***

### isSome()

> **isSome**(): `this is Some<T>`

Defined in: [packages/std/src/option/interface.ts:324](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L324)

Returns `true` if the option is [Some](../wiki/index.TypeAlias.Some).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.isSome()).toBe(true);
expect(y.isSome()).toBe(false);
```

#### Returns

`this is Some<T>`

***

### isSomeAnd()

> **isSomeAnd**(`f`): `this is Optional<T> & { [phantom]: "some"; value: T } & boolean`

Defined in: [packages/std/src/option/interface.ts:344](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L344)

Returns `true` if the option is [Some](../wiki/index.TypeAlias.Some) and `f` returns `true`
for the contained value.

### Notes
- *Default*: If `f` throws, `false` is returned.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.isSomeAnd(n => n > 0)).toBe(true);
expect(x.isSomeAnd(_ => { throw new Error() })).toBe(false);
expect(x.isSomeAnd(n => n < 0)).toBe(false);
expect(y.isSomeAnd(n => n > 0)).toBe(false);
```

#### Parameters

##### f

(`x`) => `boolean`

#### Returns

`this is Optional<T> & { [phantom]: "some"; value: T } & boolean`

***

### iter()

> **iter**(): `IterableIterator`\<`T`, `T`, `void`\>

Defined in: [packages/std/src/option/interface.ts:370](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L370)

Returns an iterator over this option’s value, yielding it if [Some](../wiki/index.TypeAlias.Some)
or nothing if [None](../wiki/index.TypeAlias.None).

### Notes
- Yields exactly one item for [Some](../wiki/index.TypeAlias.Some), or zero items for [None](../wiki/index.TypeAlias.None).
- Compatible with `for...of` loops and spread operators.

### Example
```ts
const x = some(42);
const y = none<number>();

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

> **map**\<`U`\>(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

Defined in: [packages/std/src/option/interface.ts:389](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L389)

Maps the contained value with `f` if [Some](../wiki/index.TypeAlias.Some), returning a new
[Option](../wiki/index.TypeAlias.Option); otherwise, returns [None](../wiki/index.TypeAlias.None).

### Notes
- *Default*: If `f` throws, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.map(n => n * 2)).toStrictEqual(some(4));
expect(x.map(n => { throw new Error() })).toStrictEqual(none());
expect(y.map(n => n * 2)).toStrictEqual(none());
```

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

***

### mapAll()

#### Call Signature

> **mapAll**\<`U`\>(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

Defined in: [packages/std/src/option/interface.ts:413](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L413)

Maps this option by applying a callback to its full state, executing the
callback for both [Some](../wiki/index.TypeAlias.Some) and [None](../wiki/index.TypeAlias.None), returning a new [Option](../wiki/index.TypeAlias.Option).

Unlike [andThen](../wiki/#andthen), which only invokes the callback for [Some](../wiki/index.TypeAlias.Some),
this method always calls `f`, passing the entire [Option](../wiki/index.TypeAlias.Option) as its argument.

### Notes
- *Default*: If `f` throws, the error is silently ignored and [None](../wiki/index.TypeAlias.None)
  is returned.

### Example
```ts
const someOpt = some(42);
const noneOpt = none<number>();
const undefOpt = some(undefined);

expect(someOpt.mapAll(opt => some(opt.unwrapOr(0) + 1))).toStrictEqual(some(43));
expect(noneOpt.mapAll(opt => some(opt.unwrapOr(0) + 1))).toStrictEqual(some(1));
expect(undefOpt.mapAll(opt => some(opt.isSome() ? "some" : "none"))).toStrictEqual(some("some"));
```

##### Type Parameters

###### U

`U`

##### Parameters

###### f

(`x`) => [`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

##### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>

#### Call Signature

> **mapAll**\<`U`\>(`f`): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

Defined in: [packages/std/src/option/interface.ts:439](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L439)

Maps this option by applying a callback to its full state, executing the
callback for both [Some](../wiki/index.TypeAlias.Some) and [None](../wiki/index.TypeAlias.None), returning a [PendingOption](../wiki/index.Interface.PendingOption).

Unlike [andThen](../wiki/#andthen), which only invokes the callback for [Some](../wiki/index.TypeAlias.Some),
this method always calls `f`, passing the entire [Option](../wiki/index.TypeAlias.Option) as its argument.

### Notes
- *Default*: If `f` returns a `Promise` that rejects, the resulting
  [PendingOption](../wiki/index.Interface.PendingOption) resolves to [None](../wiki/index.TypeAlias.None).

### Example
```ts
const someOpt = some(42);
const noneOpt = none<number>();

const mappedSome = someOpt.mapAll(opt => Promise.resolve(some(opt.unwrapOr(0))));
expect(isPendingOption(mappedSome)).toBe(true);
expect(await mappedSome).toStrictEqual(some(42));

const mappedNone = noneOpt.mapAll(opt => Promise.resolve(some(opt.unwrapOr(0) + 1)));
expect(isPendingOption(mappedNone)).toBe(true);
expect(await mappedNone).toStrictEqual(some(1));
```

##### Type Parameters

###### U

`U`

##### Parameters

###### f

(`x`) => [`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>\>

##### Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>\>

***

### mapOr()

> **mapOr**\<`U`\>(`this`, `def`, `f`): `U`

Defined in: [packages/std/src/option/interface.ts:457](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L457)

Returns `f` applied to the value if [Some](../wiki/index.TypeAlias.Some), otherwise returns `def`.

### Notes
- *Default*: If `f` throws, returns `def`.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.mapOr(0, n => n * 2)).toBe(4);
expect(x.mapOr(0, _ => { throw new Error() })).toBe(0);
expect(y.mapOr(0, n => n * 2)).toBe(0);
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### def

[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

#### Returns

`U`

***

### mapOrElse()

> **mapOrElse**\<`U`\>(`this`, `mkDef`, `f`): `U`

Defined in: [packages/std/src/option/interface.ts:482](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L482)

Returns `f` applied to the contained value if [Some](../wiki/index.TypeAlias.Some), otherwise
returns the result of `mkDef`.

## Throws
- [OptionError](../wiki/index.Class.OptionError) if `mkDef` is called and throws an exception. Original
  error will be set as [OptionError.reason](../wiki/index.Class.OptionError#reason).

### Notes
- *Default*: If `f` throws, the error is silently ignored and result of
  `mkDef` is returned.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.mapOrElse(() => 0, n => n * 2)).toBe(4);
expect(x.mapOrElse(() => 1, _ => { throw new Error() })).toBe(1);
expect(() => x.mapOrElse(() => { throw new Error() }, _ => { throw new Error() })).toThrow(OptionError);
expect(y.mapOrElse(() => 0, n => n * 2)).toBe(0);
```

#### Type Parameters

##### U

`U`

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### mkDef

() => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

#### Returns

`U`

***

### match()

> **match**\<`U`, `F`\>(`this`, `f`, `g`): `U` \| `F`

Defined in: [packages/std/src/option/interface.ts:511](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L511)

Matches the option, returning `f` applied to the value if [Some](../wiki/index.TypeAlias.Some),
or `g` if [None](../wiki/index.TypeAlias.None).

## Throws
- [OptionError](../wiki/index.Class.OptionError) if `f` or `g` throws an exception, original error will be
  set as [OptionError.reason](../wiki/index.Class.OptionError#reason).

### Notes
- If `f` or `g` return a `Promise` that rejects, the caller is responsible
  for handling the rejection.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.match(n => n * 2, () => 0)).toBe(4);
expect(() => x.match(_ => { throw new Error() }, () => 0)).toThrow(OptionError);
expect(y.match(n => n * 2, () => 0)).toBe(0);
expect(() => y.match(n => n * 2, () => { throw new Error() })).toThrow(OptionError);
```

#### Type Parameters

##### U

`U`

##### F

`F` = `U`

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### f

(`x`) => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`U`\>

##### g

() => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`F`\>

#### Returns

`U` \| `F`

***

### okOr()

> **okOr**\<`E`\>(`y`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/option/interface.ts:532](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L532)

Converts to a [Result](../wiki/index.TypeAlias.Result), using `y` as the error value if [None](../wiki/index.TypeAlias.None).

[Some(v)](../wiki/index.TypeAlias.Some) is mapped to [Ok(v)](../wiki/index.TypeAlias.Ok) and [None](../wiki/index.TypeAlias.None) to
[Err(y)](../wiki/index.TypeAlias.Err).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.okOr("error")).toStrictEqual(ok(2));
expect(y.okOr("error")).toStrictEqual(err("error"));
```

#### Type Parameters

##### E

`E`

#### Parameters

##### y

[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

***

### okOrElse()

> **okOrElse**\<`E`\>(`mkErr`): [`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

Defined in: [packages/std/src/option/interface.ts:550](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L550)

Converts to a [Result](../wiki/index.TypeAlias.Result), using the result of `mkErr` as the error
value if [None](../wiki/index.TypeAlias.None).

[Some(v)](../wiki/index.TypeAlias.Some) is mapped to [Ok(v)](../wiki/index.TypeAlias.Ok) and [None](../wiki/index.TypeAlias.None)
to [Err(mkErr())](../wiki/index.TypeAlias.Err).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.okOrElse(() => "error")).toStrictEqual(ok(2));
expect(y.okOrElse(() => "error")).toStrictEqual(err("error"));
```

#### Type Parameters

##### E

`E`

#### Parameters

##### mkErr

() => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`E`\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<`T`, `E`\>

***

### or()

> **or**(`x`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:566](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L566)

Returns the current option if it is [Some](../wiki/index.TypeAlias.Some), otherwise returns `x`.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.or(some(3))).toStrictEqual(some(2));
expect(x.or(none())).toStrictEqual(some(2));
expect(y.or(some(3))).toStrictEqual(some(3));
expect(y.or(none())).toStrictEqual(none());
```

#### Parameters

##### x

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### orElse()

> **orElse**(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:585](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L585)

Returns the current option if [Some](../wiki/index.TypeAlias.Some), otherwise returns the result of `f`.

### Notes
- *Default*: If `f` throws, [None](../wiki/index.TypeAlias.None) is returned.

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.orElse(() => some(3))).toStrictEqual(some(2));
expect(y.orElse(() => some(3))).toStrictEqual(some(3));
expect(y.orElse(() => { throw new Error() })).toStrictEqual(none());
expect(y.orElse(() => none())).toStrictEqual(none());
```

#### Parameters

##### f

() => [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### replace()

> **replace**(`x`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:604](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L604)

Replaces the current value with `x` and returns the old [Option](../wiki/index.TypeAlias.Option).

### Notes
- *Mutation*: This method mutates the [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.replace(5)).toStrictEqual(some(2));
expect(x).toStrictEqual(some(5));
expect(y.replace(5)).toStrictEqual(none());
expect(y).toStrictEqual(some(5)); // y is mutated
```

#### Parameters

##### x

`T`

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### take()

> **take**(): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:623](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L623)

Takes the value out of the option, leaving [None](../wiki/index.TypeAlias.None) in its place.

### Notes
- *Mutation*: This method mutates the [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.take()).toStrictEqual(some(2));
expect(x).toStrictEqual(none());
expect(y.take()).toStrictEqual(none());
expect(y).toStrictEqual(none());
```

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### takeIf()

> **takeIf**(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:648](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L648)

Takes the value out of the [Option](../wiki/index.TypeAlias.Option), but only if `f` returns `true`.
Similar to [take](../wiki/#take), but conditional.

### Notes
- *Mutation*: This method mutates the [Option](../wiki/index.TypeAlias.Option).
- *Default*: If `f` throws, [None](../wiki/index.TypeAlias.None) is returned and the original
  value **remains unchanged**.

### Example
```ts
const x = some(2);
const y = none<number>();
const z = some(1);

expect(x.takeIf(n => n > 0)).toStrictEqual(some(2));
expect(x).toStrictEqual(none());
expect(x.takeIf(n => n < 0)).toStrictEqual(none());
expect(y.takeIf(n => n > 0)).toStrictEqual(none());
expect(z.takeIf(_ => { throw new Error() })).toStrictEqual(none())
expect(z).toStrictEqual(some(1));
```

#### Parameters

##### f

(`x`) => `boolean`

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### tap()

> **tap**(`f`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:671](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L671)

Executes `f` with a copy of this option, then returns a new copy unchanged.

Useful for side-effects like logging, works with both [Some](../wiki/index.TypeAlias.Some) and [None](../wiki/index.TypeAlias.None).

### Notes
- If `f` throws, the error is ignored.
- If `f` returns a promise, the promise is not awaited before returning.

### Example
```ts
const x = some(42);
const y = none<number>();
let log = "";

expect(x.tap(opt => (log = opt.toString()))).toStrictEqual(some(42));
expect(log).toBe("Some { 42 }");
expect(y.tap(opt => (log = opt.toString()))).toStrictEqual(none());
expect(log).toBe("None");
```

#### Parameters

##### f

(`x`) => `unknown`

#### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

***

### toPending()

> **toPending**(): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:698](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L698)

Maps this option to a [PendingOption](../wiki/index.Interface.PendingOption) by supplying a shallow
[copy](../wiki/#copy) of this option to [PendingOption](../wiki/index.Interface.PendingOption) factory.

Useful for transposing an option with `PromiseLike` value to a
[PendingOption](../wiki/index.Interface.PendingOption) with `Awaited` value.

### Notes
- *Default*: If inner `T` is a promise-like that rejects, maps to a
  [PendingOption](../wiki/index.Interface.PendingOption) with [None](../wiki/index.TypeAlias.None).

### Example
```ts
const value = { a: 1 };
const x = some(value);
const y = none<number>();
const pendingX = x.toPending();

expect(isPendingOption(pendingX)).toBe(true);
expect(await pendingX).toStrictEqual(some({ a: 1 }));
value.a = 2;
expect(await pendingX).toStrictEqual(some({ a: 2 }));
expect(await y.toPending()).toStrictEqual(none());
```

#### Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

***

### toPendingCloned()

> **toPendingCloned**(`this`): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:725](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L725)

Maps this option to a [PendingOption](../wiki/index.Interface.PendingOption) by supplying a
[clone](../wiki/#clone) of this option to [PendingOption](../wiki/index.Interface.PendingOption) factory.

Useful for transposing an option with `PromiseLike` value to a
[PendingOption](../wiki/index.Interface.PendingOption) with `Awaited` value.

### Notes
- *Default*: If inner `T` is a promise-like that rejects, maps to a
  [PendingOption](../wiki/index.Interface.PendingOption) with [None](../wiki/index.TypeAlias.None).

### Example
```ts
const value = { a: 0, clone: () => ({ a: 0 })};
const x = some(value);
const y = none<number>();
const pendingX = x.toPendingCloned();

expect(isPendingOption(pendingX)).toBe(true);
expect((await pendingX).unwrap().a).toBe(0);
value.a = 42;
expect((await pendingX).unwrap().a).toBe(0);
expect(await y.toPendingCloned()).toStrictEqual(none());
```

#### Parameters

##### this

[`Option`](../wiki/index.TypeAlias.Option)\<[`Cloneable`](../wiki/index.TypeAlias.Cloneable)\<`T`\>\>

#### Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

***

### toString()

> **toString**(): `string`

Defined in: [packages/std/src/option/interface.ts:739](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L739)

Returns a string representation of the [Option](../wiki/index.TypeAlias.Option).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.toString()).toBe("Some { 2 }");
expect(y.toString()).toBe("None");
```

#### Returns

`string`

***

### transpose()

> **transpose**\<`U`, `E`\>(`this`): [`Result`](../wiki/index.TypeAlias.Result)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>, `E`\>

Defined in: [packages/std/src/option/interface.ts:759](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L759)

Transposes an [Option](../wiki/index.TypeAlias.Option) of a [Result](../wiki/index.TypeAlias.Result) into a [Result](../wiki/index.TypeAlias.Result)
of an [Option](../wiki/index.TypeAlias.Option).

Maps `None` to `Ok(None)`, `Some(Ok(_))` to `Ok(Some(_))`,
and `Some(Err(_))` to `Err(_)`.

### Example
```ts
const x = none<Result<number, string>>();
const y = some<Result<number, string>>(ok(2));
const z = some<Result<number, string>>(err("error"));

expect(x.transpose()).toStrictEqual(ok(none()));
expect(y.transpose()).toStrictEqual(ok(some(2)));
expect(z.transpose()).toStrictEqual(err("error"));
```

#### Type Parameters

##### U

`U`

##### E

`E`

#### Parameters

##### this

[`Option`](../wiki/index.TypeAlias.Option)\<[`Result`](../wiki/index.TypeAlias.Result)\<`U`, `E`\>\>

#### Returns

[`Result`](../wiki/index.TypeAlias.Result)\<[`Option`](../wiki/index.TypeAlias.Option)\<`U`\>, `E`\>

***

### unwrap()

> **unwrap**(`this`): `T`

Defined in: [packages/std/src/option/interface.ts:776](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L776)

Returns the value if [Some](../wiki/index.TypeAlias.Some), or throws an [OptionError](../wiki/index.Class.OptionError) if [None](../wiki/index.TypeAlias.None).

## Throws
- [OptionError](../wiki/index.Class.OptionError) if this is [None](../wiki/index.TypeAlias.None)

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.unwrap()).toBe(2);
expect(() => y.unwrap()).toThrow("`Option.unwrap` - called on `None`");
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

#### Returns

`T`

***

### unwrapOr()

> **unwrapOr**(`this`, `def`): `T`

Defined in: [packages/std/src/option/interface.ts:790](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L790)

Returns the contained value if [Some](../wiki/index.TypeAlias.Some), or `def` if [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.unwrapOr(0)).toBe(2);
expect(y.unwrapOr(0)).toBe(0);
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### def

[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>

#### Returns

`T`

***

### unwrapOrElse()

> **unwrapOrElse**(`this`, `mkDef`): `T`

Defined in: [packages/std/src/option/interface.ts:809](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L809)

Returns the contained value if [Some](../wiki/index.TypeAlias.Some), or the result of `mkDef` if [None](../wiki/index.TypeAlias.None).

## Throws
- [OptionError](../wiki/index.Class.OptionError) if `mkDef` throws, original error will be set as
  [OptionError.reason](../wiki/index.Class.OptionError#reason).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.unwrapOrElse(() => 0)).toBe(2);
expect(y.unwrapOrElse(() => 0)).toBe(0);
expect(() => y.unwrapOrElse(() => { throw new Error() })).toThrow(OptionError);
```

#### Parameters

##### this

[`SettledOption`](../wiki/index.TypeAlias.SettledOption)\<`T`\>

##### mkDef

() => [`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>

#### Returns

`T`

***

### xor()

#### Call Signature

> **xor**(`y`): [`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

Defined in: [packages/std/src/option/interface.ts:825](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L825)

Returns [Some](../wiki/index.TypeAlias.Some) if exactly one of `this` or `y` is [Some](../wiki/index.TypeAlias.Some), otherwise returns [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(x.xor(some(3))).toStrictEqual(none());
expect(x.xor(none())).toStrictEqual(some(2));
expect(y.xor(some(3))).toStrictEqual(some(3));
expect(y.xor(none())).toStrictEqual(none());
```

##### Parameters

###### y

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

##### Returns

[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>

#### Call Signature

> **xor**(`y`): [`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>

Defined in: [packages/std/src/option/interface.ts:841](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/interface.ts#L841)

Returns a [PendingOption](../wiki/index.Interface.PendingOption) with [Some](../wiki/index.TypeAlias.Some) if exactly one of `this` or `y` is
[Some](../wiki/index.TypeAlias.Some), otherwise with [None](../wiki/index.TypeAlias.None).

### Example
```ts
const x = some(2);
const y = none<number>();

expect(isPendingOption(x.xor(Promise.resolve(some(3))))).toBe(true);
expect(await x.xor(Promise.resolve(some(3)))).toStrictEqual(none());
expect(await x.xor(Promise.resolve(none()))).toStrictEqual(some(2));
expect(await y.xor(Promise.resolve(some(3)))).toStrictEqual(some(3));
```

##### Parameters

###### y

[`Promise`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise)\<[`Option`](../wiki/index.TypeAlias.Option)\<`T`\>\>

##### Returns

[`PendingOption`](../wiki/index.Interface.PendingOption)\<[`Awaited`](https://www.typescriptlang.org/docs/handbook/utility-types.html#awaitedtype)\<`T`\>\>
