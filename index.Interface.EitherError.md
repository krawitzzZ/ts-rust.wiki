[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / EitherError

# Interface: EitherError\<E\>

Defined in: [packages/std/src/result/interface.ts:84](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L84)

Base interface for [CheckedError](../wiki/index.TypeAlias.CheckedError) instances, providing methods to inspect
and handle the contained error.

## Extends

- [`Error`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Error)

## Type Parameters

### E

`E`

## Properties

### cause?

> `optional` **cause**: `unknown`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es2022.error.d.ts:26

#### Inherited from

`Error.cause`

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

### stack?

> `optional` **stack**: `string`

Defined in: node\_modules/.pnpm/typescript@5.7.3/node\_modules/typescript/lib/lib.es5.d.ts:1078

#### Inherited from

`Error.stack`

## Methods

### handle()

> **handle**\<`T`\>(`f`, `g`): `T`

Defined in: [packages/std/src/result/interface.ts:92](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L92)

Applies one of two functions to the contained error based on its type.

Applies the first function in case the inner error is unexpected
[ResultError](../wiki/index.Class.ResultError), or the second function if the inner error is
expected `E`.

#### Type Parameters

##### T

`T`

#### Parameters

##### f

(`e`) => `T`

##### g

(`e`) => `T`

#### Returns

`T`

***

### isExpected()

> **isExpected**(): `this is ExpectedError<E>`

Defined in: [packages/std/src/result/interface.ts:97](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L97)

Checks if this is an expected error, narrowing to [ExpectedError](../wiki/index.TypeAlias.ExpectedError).

#### Returns

`this is ExpectedError<E>`

***

### isUnexpected()

> **isUnexpected**(): `this is UnexpectedError<E>`

Defined in: [packages/std/src/result/interface.ts:102](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/interface.ts#L102)

Checks if this is an unexpected error, narrowing to [UnexpectedError](../wiki/index.TypeAlias.UnexpectedError).

#### Returns

`this is UnexpectedError<E>`
