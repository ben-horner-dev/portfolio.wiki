[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ServerDevelopmentLogger

# Class: ServerDevelopmentLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:202](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L202)

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ServerDevelopmentLogger**(): `ServerDevelopmentLogger`

#### Returns

`ServerDevelopmentLogger`

#### Inherited from

`BaseLogger.constructor`

## Properties

### level

> **level**: `LogLevelDefault` = `LogLevelDefault.DEBUG`

Defined in: [apps/frontend/src/lib/logger/logger.ts:203](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L203)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`_obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:226](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L226)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:218](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L218)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:210](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L210)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:54](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L54)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:206](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L206)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:222](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L222)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:214](https://github.com/benhorner-dev/portfolio/blob/8efe53e2ff3c6539be33b8aafd4defbb6c2cd8e1/apps/frontend/src/lib/logger/logger.ts#L214)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.warn`
