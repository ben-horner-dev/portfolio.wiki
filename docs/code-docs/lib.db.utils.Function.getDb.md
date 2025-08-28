[frontend](../wiki/packages) / [lib/db/utils](../wiki/lib.db.utils) / getDb

# Function: getDb()

## Call Signature

> **getDb**(`uri`, `env`): `Promise`\<\{ `close`: () => `Promise`\<`void`\>; `db`: [`Database`](../wiki/lib.db.types.TypeAlias.Database); \}\>

Defined in: [apps/frontend/src/lib/db/utils.ts:19](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/db/utils.ts#L19)

### Parameters

#### uri

`string`

#### env

[`DEVELOPMENT`](../wiki/constants.Enumeration.Environment#development)

### Returns

`Promise`\<\{ `close`: () => `Promise`\<`void`\>; `db`: [`Database`](../wiki/lib.db.types.TypeAlias.Database); \}\>

## Call Signature

> **getDb**(`uri`, `env`): `Promise`\<\{ `close`: () => `Promise`\<`void`\>; `db`: [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase); \}\>

Defined in: [apps/frontend/src/lib/db/utils.ts:26](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/db/utils.ts#L26)

### Parameters

#### uri

`string`

#### env

[`PRODUCTION`](../wiki/constants.Enumeration.Environment#production)

### Returns

`Promise`\<\{ `close`: () => `Promise`\<`void`\>; `db`: [`ServerLessDatabase`](../wiki/lib.db.types.TypeAlias.ServerLessDatabase); \}\>

## Call Signature

> **getDb**(`uri`, `env?`): `Promise`\<\{ `close`: () => `Promise`\<`void`\>; `db`: [`Database`](../wiki/lib.db.types.TypeAlias.Database); \}\>

Defined in: [apps/frontend/src/lib/db/utils.ts:33](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/db/utils.ts#L33)

### Parameters

#### uri

`string`

#### env?

[`DEVELOPMENT`](../wiki/constants.Enumeration.Environment#development)

### Returns

`Promise`\<\{ `close`: () => `Promise`\<`void`\>; `db`: [`Database`](../wiki/lib.db.types.TypeAlias.Database); \}\>
