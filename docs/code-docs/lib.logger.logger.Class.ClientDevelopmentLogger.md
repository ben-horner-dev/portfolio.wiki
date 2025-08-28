[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / ClientDevelopmentLogger

# Class: ClientDevelopmentLogger

Defined in: [apps/frontend/src/lib/logger/logger.ts:218](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L218)

Logger implementation for client development environment.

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

Defined in: [apps/frontend/src/lib/logger/logger.ts:219](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L219)

#### Overrides

`BaseLogger.level`

## Methods

### child()

> **child**(`_obj?`): [`Logger`](../wiki/lib.logger.logger.Interface.Logger)

Defined in: [apps/frontend/src/lib/logger/logger.ts:272](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L272)

Creates a child logger for the client development logger.

#### Parameters

##### \_obj?

`unknown`

Optional object containing additional context.

#### Returns

[`Logger`](../wiki/lib.logger.logger.Interface.Logger)

A new ClientDevelopmentLogger instance.

#### Overrides

`BaseLogger.child`

***

### debug()

> **debug**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:254](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L254)

Logs a debug message to the console.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.debug`

***

### error()

> **error**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:236](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L236)

Logs an error message to the console.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.error`

***

### formatMessage()

> `protected` **formatMessage**(`msg`, `args`): `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:132](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L132)

Formats a message and its arguments into a single string.

#### Parameters

##### msg

`unknown`

The main message.

##### args

`unknown`[]

Additional arguments.

#### Returns

`string`

A formatted string.

#### Inherited from

`BaseLogger.formatMessage`

***

### info()

> **info**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:227](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L227)

Logs an informational message to the console.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.info`

***

### trace()

> **trace**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:263](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L263)

Logs a trace message to the console.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.trace`

***

### warn()

> **warn**(`msg`, ...`args`): `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:245](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/logger/logger.ts#L245)

Logs a warning message to the console.

#### Parameters

##### msg

`unknown`

The message to log.

##### args

...`unknown`[]

Additional arguments to log.

#### Returns

`void`

#### Overrides

`BaseLogger.warn`
