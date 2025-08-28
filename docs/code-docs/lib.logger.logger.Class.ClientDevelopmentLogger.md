[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ClientDevelopmentLogger

# Class: ClientDevelopmentLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:109](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L109)

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ClientDevelopmentLogger**(): `ClientDevelopmentLogger`

#### Returns

`ClientDevelopmentLogger`

#### Inherited from

`BaseLogger.constructor`

## Properties

### level

> **level**: `LogLevelDefault` = `LogLevelDefault.DEBUG`

Defined in: [apps/frontend/src/lib/logger/logger.ts:110](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L110)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`_obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:133](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L133)

#### Parameters

##### \_obj?

`unknown`

#### Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

#### Overrides

`BaseLogger.child`

***

### debug()

> **debug**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:125](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L125)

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

> **error**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:117](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L117)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.error`

***

### formatMessage()

> `protected` **formatMessage**(`msg`, `args`): `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:54](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L54)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:113](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L113)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:129](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L129)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:121](https://github.com/benhorner-dev/portfolio/blob/f534aaf1f73a04187e6ae751824f0529f9a5b5bb/apps/frontend/src/lib/logger/logger.ts#L121)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.warn`
