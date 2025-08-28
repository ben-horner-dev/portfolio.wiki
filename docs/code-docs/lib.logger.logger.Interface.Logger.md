[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / Logger

# Interface: Logger

Defined in: [apps/frontend/src/lib/logger/logger.ts:5](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L5)

## Properties

### child()

> **child**: (`obj?`) => `Logger`

Defined in: [apps/frontend/src/lib/logger/logger.ts:11](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L11)

#### Parameters

##### obj?

`unknown`

#### Returns

`Logger`

***

### debug()

> **debug**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:9](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L9)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

***

### error()

> **error**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:7](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L7)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

***

### info()

> **info**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:6](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L6)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

***

### level

> **level**: `string`

Defined in: [apps/frontend/src/lib/logger/logger.ts:12](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L12)

***

### trace()

> **trace**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:10](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L10)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`

***

### warn()

> **warn**: (`msg`, ...`args`) => `void`

Defined in: [apps/frontend/src/lib/logger/logger.ts:8](https://github.com/benhorner-dev/portfolio/blob/b36122b529094f4aeb10592c7df5ce83d5ce1b44/apps/frontend/src/lib/logger/logger.ts#L8)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`
