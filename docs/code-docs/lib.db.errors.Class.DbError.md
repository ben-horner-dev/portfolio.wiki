[frontend](../wiki/packages) / [lib/db/errors](../wiki/lib.db.errors) / DbError

# Class: DbError

Defined in: [apps/frontend/src/lib/db/errors.ts:1](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/db/errors.ts#L1)

## Extends

- `Error`

## Extended by

- [`DbOpError`](../wiki/lib.db.errors.Class.DbOpError)
- [`DbClientError`](../wiki/lib.db.errors.Class.DbClientError)
- [`DbQueryError`](../wiki/lib.db.errors.Class.DbQueryError)

## Constructors

### Constructor

> **new DbError**(`message`): `DbError`

Defined in: [apps/frontend/src/lib/db/errors.ts:2](https://github.com/benhorner-dev/portfolio/blob/0e9d0e504e7eee41beb58859ec8f4465c8293147/apps/frontend/src/lib/db/errors.ts#L2)

#### Parameters

##### message

`string`

#### Returns

`DbError`

#### Overrides

`Error.constructor`
