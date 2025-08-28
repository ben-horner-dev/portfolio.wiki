[frontend](../wiki/packages) / [lib/db/errors](../wiki/lib.db.errors) / DbError

# Class: DbError

Defined in: [apps/frontend/src/lib/db/errors.ts:1](https://github.com/benhorner-dev/portfolio/blob/3ca24188925ecc73a95e263a9d1416d74938895a/apps/frontend/src/lib/db/errors.ts#L1)

## Extends

- `Error`

## Extended by

- [`DbOpError`](../wiki/lib.db.errors.Class.DbOpError)
- [`DbClientError`](../wiki/lib.db.errors.Class.DbClientError)
- [`DbQueryError`](../wiki/lib.db.errors.Class.DbQueryError)

## Constructors

### Constructor

> **new DbError**(`message`): `DbError`

Defined in: [apps/frontend/src/lib/db/errors.ts:2](https://github.com/benhorner-dev/portfolio/blob/3ca24188925ecc73a95e263a9d1416d74938895a/apps/frontend/src/lib/db/errors.ts#L2)

#### Parameters

##### message

`string`

#### Returns

`DbError`

#### Overrides

`Error.constructor`
