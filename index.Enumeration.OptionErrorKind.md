[@ts-rust/std](../wiki/modules) / [index](../wiki/index) / OptionErrorKind

# Enumeration: OptionErrorKind

Defined in: [packages/std/src/option/error.ts:12](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/error.ts#L12)

Enumerates error codes specific to [Option](../wiki/index.TypeAlias.Option) operations.

These codes are used in [OptionError](../wiki/index.Class.OptionError) instances thrown by methods like
[unwrap](../wiki/index.Interface.Optional#unwrap) or [expect](../wiki/index.Interface.Optional#expect) when operations
fail due to the state of the option.

## Enumeration Members

### ExpectCalledOnNone

> **ExpectCalledOnNone**: `"ExpectCalledOnNone"`

Defined in: [packages/std/src/option/error.ts:14](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/error.ts#L14)

***

### PredicateException

> **PredicateException**: `"PredicateException"`

Defined in: [packages/std/src/option/error.ts:16](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/error.ts#L16)

***

### UnwrapCalledOnNone

> **UnwrapCalledOnNone**: `"UnwrapCalledOnNone"`

Defined in: [packages/std/src/option/error.ts:15](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/error.ts#L15)

***

### ValueAccessedOnNone

> **ValueAccessedOnNone**: `"ValueAccessedOnNone"`

Defined in: [packages/std/src/option/error.ts:13](https://github.com/krawitzzZ/ts-rust/blob/944333f6974b2e11db0205223e3b73e45685b8cc/packages/std/src/option/error.ts#L13)
