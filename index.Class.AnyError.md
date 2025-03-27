[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / AnyError

# Class: AnyError\<T\>

Defined in: [packages/std/src/error/any.error.ts:26](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L26)

A generic error class extending `Error` with a typed `kind` and optional `reason`.

This class provides a structured way to represent errors with a category (`kind`) of a
primitive type (e.g., string, number, enum) and an optional underlying cause (`reason`).
The error message is automatically formatted to include both the `kind` and `reason`
(if provided), making it suitable for categorized error handling in libraries or
applications.

## Extends

- [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)

## Extended by

- [`OptionError`](../wiki/index.Class.OptionError)
- [`ResultError`](../wiki/index.Class.ResultError)

## Type Parameters

### T

`T` *extends* [`Primitive`](../wiki/index.TypeAlias.Primitive)

The type of the error `kind`, constrained to [Primitive](../wiki/index.TypeAlias.Primitive) (e.g., string, number, enum).

### Example
```ts
const err1 = new AnyError("Invalid input", "ValidationError");
const err2 = new AnyError("File not found", 404, new Error("ENOENT"));

expect(err1.message).toBe("[ValidationError] Invalid input.");
expect(err2.message).toBe("[404] File not found. Reason: ENOENT");
expect(err2.kind).toBe(404);
expect(err2.reason.message).toBe("ENOENT");
```

## Constructors

### Constructor

> **new AnyError**\<`T`\>(`message`, `kind`, `reason`?): `AnyError`\<`T`\>

Defined in: [packages/std/src/error/any.error.ts:56](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L56)

Constructs a new AnyError instance with a message, kind,
and optional reason.

The error’s message is formatted as `[kind] message` or `[kind] message. Reason: reason`
if a `reason` is provided. The `name` is set to the constructor’s name,
and the `reason` is normalized to an `Error` instance.

#### Parameters

##### message

`string`

The descriptive message for the error.

##### kind

`T`

The category or type of the error, a primitive value.

##### reason?

`unknown`

An optional underlying cause, which can be any value (converted to `Error` if not already).

#### Returns

`AnyError`\<`T`\>

#### Overrides

`Error.constructor`

## Properties

### cause?

> `optional` **cause**: `unknown`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es2022.error.d.ts:26

#### Inherited from

`Error.cause`

***

### kind

> `readonly` **kind**: `T`

Defined in: [packages/std/src/error/any.error.ts:33](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L33)

The category or type of the error, represented as a primitive value.

This readonly property identifies the error’s kind, such as a string code
or numeric status, and is set during construction.

***

### message

> **message**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1077

#### Inherited from

`Error.message`

***

### name

> **name**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1076

#### Inherited from

`Error.name`

***

### reason

> `readonly` **reason**: [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)

Defined in: [packages/std/src/error/any.error.ts:42](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/error/any.error.ts#L42)

The underlying cause of the error, represented as an `Error` instance.

This readonly property holds the `reason` provided during construction,
normalized to an `Error` object. If no `reason` is given, it defaults to
an error wrapping the `kind`.

***

### stack?

> `optional` **stack**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

`Error.stack`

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

`Error.prepareStackTrace`

***

### stackTraceLimit

> `static` **stackTraceLimit**: `number`

Defined in: node\_modules/.pnpm/@types+node@20.17.22/node\_modules/@types/node/globals.d.ts:100

#### Inherited from

`Error.stackTraceLimit`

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

`Error.captureStackTrace`
