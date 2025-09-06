[frontend](../wiki/packages) / [lib/explore/types](../wiki/lib.explore.types) / Tool

# Interface: Tool\<T\>

Defined in: [apps/frontend/src/lib/explore/types.ts:288](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L288)

Represents a tool that the agent can invoke, including its name, description, and invocation method.

## Typeparam

T - The type of input that the tool accepts.

## Type Parameters

### T

`T` = `unknown`

## Properties

### description

> **description**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:292](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L292)

A description of what the tool does

***

### name

> **name**: `string`

Defined in: [apps/frontend/src/lib/explore/types.ts:290](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L290)

The name of the tool

## Methods

### invoke()

> **invoke**(`input`): `Promise`\<`string` \| `ToolMessage`\>

Defined in: [apps/frontend/src/lib/explore/types.ts:294](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/types.ts#L294)

A method to invoke the tool with the given input

#### Parameters

##### input

`T`

#### Returns

`Promise`\<`string` \| `ToolMessage`\>
