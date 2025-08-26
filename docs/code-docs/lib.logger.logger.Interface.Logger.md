[frontend](../wiki/packages) / [lib/logger/logger](../wiki/lib.logger.logger) / Logger

# Interface: Logger

Defined in: [lib/logger/logger.ts:3](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L3)

## Properties

### child()

> **child**: (`obj?`) => `Logger`

Defined in: [lib/logger/logger.ts:9](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L9)

#### Parameters

##### obj?

`unknown`

#### Returns

`Logger`

***

### debug()

> **debug**: (`msg`, ...`args`) => `void`

Defined in: [lib/logger/logger.ts:7](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L7)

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

Defined in: [lib/logger/logger.ts:5](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L5)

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

Defined in: [lib/logger/logger.ts:4](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L4)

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

Defined in: [lib/logger/logger.ts:10](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L10)

***

### trace()

> **trace**: (`msg`, ...`args`) => `void`

Defined in: [lib/logger/logger.ts:8](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L8)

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

Defined in: [lib/logger/logger.ts:6](https://github.com/benhorner-dev/portfolio/blob/eeec8d7996aa445b63765ec882478d554d927bc5/apps/frontend/src/lib/logger/logger.ts#L6)

#### Parameters

##### msg

`unknown`

##### args

...`unknown`[]

#### Returns

`void`
