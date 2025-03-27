[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / ResultError

# Class: ResultError

Defined in: [packages/std/src/result/error.ts:61](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L61)

An error class for [Result](../wiki/index.TypeAlias.Result) operations, extending [AnyError](../wiki/index.Class.AnyError) with
specific [ResultErrorKind](../wiki/index.Enumeration.ResultErrorKind) codes.

This class represents failures tied to [Result](../wiki/index.TypeAlias.Result) methods, such as accessing
a value from an [Err](../wiki/index.TypeAlias.Err) or an error from an [Ok](../wiki/index.TypeAlias.Ok). It provides a structured
way to handle such failures by embedding a [ResultErrorKind](../wiki/index.Enumeration.ResultErrorKind) and an optional
`reason` for additional context.

### Example
```ts
const res = err<number, string>("failure");
try {
  res.unwrap();
} catch (e) {
  if (e instanceof ResultError) {
    console.log(e.kind); // "UnwrapCalledOnErr"
    console.log(e.message); // "[UnwrapCalledOnErr] `unwrap`: called on `Err`."
  }
}
```

## Extends

- [`AnyError`](../wiki/index.Class.AnyError)\<[`ResultErrorKind`](../wiki/index.Enumeration.ResultErrorKind)\>

## Implements

- [`Clone`](../wiki/index.Interface.Clone)\<`ResultError`\>

## Constructors

### Constructor

> **new ResultError**(`message`, `kind`, `reason`?): `ResultError`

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

[`ResultErrorKind`](../wiki/index.Enumeration.ResultErrorKind)

The category or type of the error, a primitive value.

##### reason?

`unknown`

An optional underlying cause, which can be any value (converted to `Error` if not already).

#### Returns

`ResultError`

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

> `readonly` **kind**: [`ResultErrorKind`](../wiki/index.Enumeration.ResultErrorKind)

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

### clone()

> **clone**(`this`): `ResultError`

Defined in: [packages/std/src/result/error.ts:78](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L78)

Creates a deep clone of this ResultError, duplicating all properties
and ensuring no shared references.

This method constructs a new ResultError instance with the same `kind`
and a cloned `reason`. Since `kind` is a [Primitive](../wiki/index.TypeAlias.Primitive), it is copied as-is,
while `reason` (an `Error`) is recreated with its `message` and, if available,
its `stack` or `cause`. The `message` and `name` are regenerated to match the
original formatting, and the `stack` trace is set to the new instance’s call
context (though it may be copied if supported).

#### Parameters

##### this

`ResultError`

#### Returns

`ResultError`

A new deeply cloned ResultError instance.

#### Implementation of

[`Clone`](../wiki/index.Interface.Clone).[`clone`](../wiki/index.Interface.Clone#clone)

***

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
