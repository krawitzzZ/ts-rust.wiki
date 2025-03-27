[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / OptionError

# Class: OptionError

Defined in: [packages/std/src/option/error.ts:52](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/error.ts#L52)

An error thrown by [Option](../wiki/index.TypeAlias.Option) methods when operations fail due to the option's state
or unexpected conditions.

This class extends [AnyError](../wiki/index.Class.AnyError) with error kinds specific to [Option](../wiki/index.TypeAlias.Option)
operations, as defined in [OptionErrorKind](../wiki/index.Enumeration.OptionErrorKind). It is typically thrown by methods like
[unwrap](../wiki/index.Interface.Optional#unwrap), [expect](../wiki/index.Interface.Optional#expect), or others that enforce
strict access or behavior on [Some](../wiki/index.TypeAlias.Some) or [None](../wiki/index.TypeAlias.None) variants. Use it to handle
failures gracefully in a type-safe manner, inspecting the [OptionErrorKind](../wiki/index.Enumeration.OptionErrorKind) to
determine the cause.

### Example
```ts
const opt = none<number>();
try {
  opt.unwrap();
} catch (e) {
  expect(e).toBeInstanceOf(OptionError);
  expect(e.kind).toBe(OptionErrorKind.UnwrapCalledOnNone);
  expect(e.message).toBe("`unwrap`: called on `None`");
}
```

## Extends

- [`AnyError`](../wiki/index.Class.AnyError)\<[`OptionErrorKind`](../wiki/index.Enumeration.OptionErrorKind)\>

## Constructors

### Constructor

> **new OptionError**(`message`, `kind`, `reason`?): `OptionError`

Defined in: [packages/std/src/error/any.error.ts:56](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L56)

Constructs a new [AnyError](../wiki/index.Class.AnyError) instance with a message, kind,
and optional reason.

The error’s message is formatted as `[kind] message` or `[kind] message. Reason: reason`
if a `reason` is provided. The `name` is set to the constructor’s name,
and the `reason` is normalized to an `Error` instance.

#### Parameters

##### message

`string`

The descriptive message for the error.

##### kind

[`OptionErrorKind`](../wiki/index.Enumeration.OptionErrorKind)

The category or type of the error, a primitive value.

##### reason?

`unknown`

An optional underlying cause, which can be any value (converted to `Error` if not already).

#### Returns

`OptionError`

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`constructor`](../wiki/index.Class.AnyError#constructor)

## Properties

### cause?

> `optional` **cause**: `unknown`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es2022.error.d.ts:26

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`cause`](../wiki/index.Class.AnyError#cause)

***

### kind

> `readonly` **kind**: [`OptionErrorKind`](../wiki/index.Enumeration.OptionErrorKind)

Defined in: [packages/std/src/error/any.error.ts:33](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L33)

The category or type of the error, represented as a primitive value.

This readonly property identifies the error’s kind, such as a string code
or numeric status, and is set during construction.

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`kind`](../wiki/index.Class.AnyError#kind)

***

### message

> **message**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1077

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`message`](../wiki/index.Class.AnyError#message)

***

### name

> **name**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`name`](../wiki/index.Class.AnyError#name)

***

### reason

> `readonly` **reason**: [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)

Defined in: [packages/std/src/error/any.error.ts:42](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L42)

The underlying cause of the error, represented as an `Error` instance.

This readonly property holds the `reason` provided during construction,
normalized to an `Error` object. If no `reason` is given, it defaults to
an error wrapping the `kind`.

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`reason`](../wiki/index.Class.AnyError#reason)

***

### stack?

> `optional` **stack**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`stack`](../wiki/index.Class.AnyError#stack)

***

### prepareStackTrace()?

> `static` `optional` **prepareStackTrace**: (`err`, `stackTraces`) => `any`

Defined in: node\_modules/.pnpm/@types+node@20.17.22/node\_modules/@types/node/globals.d.ts:98

Optional override for formatting stack traces

#### Parameters

##### err

[`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)

##### stackTraces

`CallSite`[]

#### Returns

`any`

#### See

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`prepareStackTrace`](../wiki/index.Class.AnyError#preparestacktrace)

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/.pnpm/@types+node@20.17.22/node\_modules/@types/node/globals.d.ts:100

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`stackTraceLimit`](../wiki/index.Class.AnyError#stacktracelimit)

## Methods

### captureStackTrace()

> `static` **captureStackTrace**(`targetObject`, `constructorOpt`?): `void`

Defined in: node\_modules/.pnpm/@types+node@20.17.22/node\_modules/@types/node/globals.d.ts:91

Create .stack property on a target object

#### Parameters

##### targetObject

`object`

##### constructorOpt?

[`Function`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Function)

#### Returns

`void`

#### Inherited from

[`AnyError`](../wiki/index.Class.AnyError).[`captureStackTrace`](../wiki/index.Class.AnyError#capturestacktrace)
