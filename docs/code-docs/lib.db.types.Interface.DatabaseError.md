[frontend](../wiki/packages) / [lib/db/types](../wiki/lib.db.types) / DatabaseError

# Interface: DatabaseError

Defined in: [apps/frontend/src/lib/db/types.ts:57](https://github.com/benhorner-dev/portfolio/blob/fc63b3561a53f963c482e279519a4050f5e23272/apps/frontend/src/lib/db/types.ts#L57)

## Extends

- `Error`

## Extended by

- [`PostgresError`](../wiki/lib.db.types.Interface.PostgresError)

## Properties

### cause?

> `optional` **cause**: `object`

Defined in: [apps/frontend/src/lib/db/types.ts:58](https://github.com/benhorner-dev/portfolio/blob/fc63b3561a53f963c482e279519a4050f5e23272/apps/frontend/src/lib/db/types.ts#L58)

#### code?

> `optional` **code**: `string`

#### constraint\_name?

> `optional` **constraint\_name**: `string`

#### message?

> `optional` **message**: `string`

#### Overrides

`Error.cause`
