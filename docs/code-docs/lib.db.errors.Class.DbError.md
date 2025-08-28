[frontend](../wiki/packages) / [lib/db/errors](../wiki/lib.db.errors) / DbError

# Class: DbError

Defined in: [apps/frontend/src/lib/db/errors.ts:1](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/db/errors.ts#L1)

## Extends

- `Error`

## Extended by

- [`DbOpError`](../wiki/lib.db.errors.Class.DbOpError)
- [`DbClientError`](../wiki/lib.db.errors.Class.DbClientError)
- [`DbQueryError`](../wiki/lib.db.errors.Class.DbQueryError)

## Constructors

### Constructor

> **new DbError**(`message`): `DbError`

Defined in: [apps/frontend/src/lib/db/errors.ts:2](https://github.com/benhorner-dev/portfolio/blob/35fc4c7f79c87b6d58371753b39668403ddf328b/apps/frontend/src/lib/db/errors.ts#L2)

#### Parameters

##### message

`string`

#### Returns

`DbError`

#### Overrides

`Error.constructor`
