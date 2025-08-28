[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ClientProductionLogger

# Class: ClientProductionLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:61](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L61)

## Extends

- `BaseLogger`

## Constructors

### Constructor

> **new ClientProductionLogger**(): `ClientProductionLogger`

#### Returns

`ClientProductionLogger`

#### Inherited from

`BaseLogger.constructor`

## Properties

### level

> **level**: `LogLevelDefault` = `LogLevelDefault.INFO`

Defined in: [apps/frontend/src/lib/logger/logger.ts:62](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L62)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`_obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:104](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L104)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:92](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L92)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:73](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L73)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:54](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L54)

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:64](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L64)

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

> **trace**(`_`, ...`__`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:50](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L50)

#### Parameters

##### \_

`unknown`

##### \_\_

...`unknown`[]

#### Returns

`void`

#### Inherited from

`BaseLogger.trace`

***

### warn()

> **warn**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:83](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/logger/logger.ts#L83)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

#### Overrides

`BaseLogger.warn`
