[frontend](../wiki/packages) / [lib/errorBoundary/errorBoundary](../wiki/lib.errorBoundary.errorBoundary) / ErrorBoundary

# Class: ErrorBoundary

Defined in: [lib/errorBoundary/errorBoundary.tsx:14](https://github.com/benhorner-dev/portfolio/blob/33cfd31e07d524ed6f6a9ae60b8030a67d71707b/apps/frontend/src/lib/errorBoundary/errorBoundary.tsx#L14)

## Extends

- `Component`\<`Props`, `State`\>

## Constructors

### Constructor

> **new ErrorBoundary**(`props`): `ErrorBoundary`

Defined in: [lib/errorBoundary/errorBoundary.tsx:15](https://github.com/benhorner-dev/portfolio/blob/33cfd31e07d524ed6f6a9ae60b8030a67d71707b/apps/frontend/src/lib/errorBoundary/errorBoundary.tsx#L15)

#### Parameters

##### props

`Props`

#### Returns

`ErrorBoundary`

#### Overrides

`React.Component<Props, State>.constructor`

## Methods

### componentDidCatch()

> **componentDidCatch**(`error`, `errorInfo`): `void`

Defined in: [lib/errorBoundary/errorBoundary.tsx:24](https://github.com/benhorner-dev/portfolio/blob/33cfd31e07d524ed6f6a9ae60b8030a67d71707b/apps/frontend/src/lib/errorBoundary/errorBoundary.tsx#L24)

Catches exceptions generated in descendant components. Unhandled exceptions will cause
the entire component tree to unmount.

#### Parameters

##### error

`Error`

##### errorInfo

`ErrorInfo`

#### Returns

`void`

#### Overrides

`React.Component.componentDidCatch`

***

### render()

> **render**(): `undefined` \| `null` \| `string` \| `number` \| `bigint` \| `boolean` \| `Element` \| `Iterable`\<`ReactNode`, `any`, `any`\> \| `Promise`\<`AwaitedReactNode`\>

Defined in: [lib/errorBoundary/errorBoundary.tsx:28](https://github.com/benhorner-dev/portfolio/blob/33cfd31e07d524ed6f6a9ae60b8030a67d71707b/apps/frontend/src/lib/errorBoundary/errorBoundary.tsx#L28)

#### Returns

`undefined` \| `null` \| `string` \| `number` \| `bigint` \| `boolean` \| `Element` \| `Iterable`\<`ReactNode`, `any`, `any`\> \| `Promise`\<`AwaitedReactNode`\>

#### Overrides

`React.Component.render`

***

### getDerivedStateFromError()

> `static` **getDerivedStateFromError**(`error`): `State`

Defined in: [lib/errorBoundary/errorBoundary.tsx:20](https://github.com/benhorner-dev/portfolio/blob/33cfd31e07d524ed6f6a9ae60b8030a67d71707b/apps/frontend/src/lib/errorBoundary/errorBoundary.tsx#L20)

#### Parameters

##### error

`Error`

#### Returns

`State`
