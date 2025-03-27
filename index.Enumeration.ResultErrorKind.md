[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / ResultErrorKind

# Enumeration: ResultErrorKind

Defined in: [packages/std/src/result/error.ts:25](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L25)

Enumerates error codes specific to [Result](../wiki/index.TypeAlias.Result) operations.

These codes categorize failures in [ResultError](../wiki/index.Class.ResultError) instances thrown by methods
such as [unwrap](../wiki/index.Interface.Resultant#unwrap) or [expect](../wiki/index.Interface.Resultant#expect)
when the result’s state (e.g., [Ok](../wiki/index.TypeAlias.Ok) or [Err](../wiki/index.TypeAlias.Err)) doesn’t match the
operation’s expectations.

## Enumeration Members

### ErrorAccessedOnOk

> **ErrorAccessedOnOk**: `"ErrorAccessedOnOk"`

Defined in: [packages/std/src/result/error.ts:26](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L26)

***

### ExpectCalledOnErr

> **ExpectCalledOnErr**: `"ExpectCalledOnErr"`

Defined in: [packages/std/src/result/error.ts:28](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L28)

***

### ExpectErrCalledOnOk

> **ExpectErrCalledOnOk**: `"ExpectErrCalledOnOk"`

Defined in: [packages/std/src/result/error.ts:29](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L29)

***

### FlattenCalledOnFlatResult

> **FlattenCalledOnFlatResult**: `"FlattenCalledOnFlatResult"`

Defined in: [packages/std/src/result/error.ts:32](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L32)

***

### FromOptionException

> **FromOptionException**: `"FromOptionException"`

Defined in: [packages/std/src/result/error.ts:35](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L35)

***

### PredicateException

> **PredicateException**: `"PredicateException"`

Defined in: [packages/std/src/result/error.ts:34](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L34)

***

### ResultRejection

> **ResultRejection**: `"ResultRejection"`

Defined in: [packages/std/src/result/error.ts:33](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L33)

***

### Unexpected

> **Unexpected**: `"Unexpected"`

Defined in: [packages/std/src/result/error.ts:36](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L36)

***

### UnwrapCalledOnErr

> **UnwrapCalledOnErr**: `"UnwrapCalledOnErr"`

Defined in: [packages/std/src/result/error.ts:30](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L30)

***

### UnwrapErrCalledOnOk

> **UnwrapErrCalledOnOk**: `"UnwrapErrCalledOnOk"`

Defined in: [packages/std/src/result/error.ts:31](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L31)

***

### ValueAccessedOnErr

> **ValueAccessedOnErr**: `"ValueAccessedOnErr"`

Defined in: [packages/std/src/result/error.ts:27](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/result/error.ts#L27)
