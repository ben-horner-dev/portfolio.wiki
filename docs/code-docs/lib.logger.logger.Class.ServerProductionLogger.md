[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ServerProductionLogger

# Class: ServerProductionLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:138](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L138)

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ServerProductionLogger**(`pinoLogger`): `ServerProductionLogger`

Defined in: [apps/frontend/src/lib/logger/logger.ts:142](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L142)

#### Parameters

##### pinoLogger

`Logger`

#### Returns

`ServerProductionLogger`

#### Overrides

`BaseLogger.constructor`

## Properties

### level

> **level**: `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:140](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L140)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:196](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L196)

#### Parameters

##### obj?

`unknown`

#### Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

#### Overrides

`BaseLogger.child`

***

### debug()

> **debug**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:178](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L178)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.debug`

***

### error()

> **error**(`msg`, ...`args`): `undefined` \| `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:158](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L158)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`undefined` \| `string`

#### Overrides

`BaseLogger.error`

***

### formatMessage()

> `protected` **formatMessage**(`msg`, `args`): `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:54](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L54)

#### Parameters

##### msg

`unknown`

##### args

`unknown`[]

#### Returns

`string`

#### Inherited from

`BaseLogger.formatMessage`

***

### info()

> **info**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:148](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L148)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.info`

***

### trace()

> **trace**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:191](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L191)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.trace`

***

### warn()

> **warn**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:168](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/logger/logger.ts#L168)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.warn`
