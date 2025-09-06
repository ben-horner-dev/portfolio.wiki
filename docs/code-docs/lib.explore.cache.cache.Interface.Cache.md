[frontend](../wiki/packages) / [lib/explore/cache/cache](../wiki/lib.explore.cache.cache) / Cache

# Interface: Cache

Defined in: [apps/frontend/src/lib/explore/cache/cache.ts:20](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/cache/cache.ts#L20)

Represents a generic cache interface.
 Cache

## Methods

### get()

> **get**(`key`): `Promise`\<`null` \| `string`\>

Defined in: [apps/frontend/src/lib/explore/cache/cache.ts:29](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/cache/cache.ts#L29)

Retrieves a value from the cache by its key.

#### Parameters

##### key

`string`

The key of the value to retrieve.

#### Returns

`Promise`\<`null` \| `string`\>

A promise that resolves to the cached value or null if not found.

#### Throws

Will throw an error if the cache retrieval fails.

#### Example

```ts
const value = await cache.get('myKey');
```

***

### hget()

> **hget**(`key`, `field`): `Promise`\<`null` \| `string`\>

Defined in: [apps/frontend/src/lib/explore/cache/cache.ts:51](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/cache/cache.ts#L51)

Retrieves a value from a hash in the cache by its key and field.

#### Parameters

##### key

`string`

The key of the hash.

##### field

`string`

The field within the hash to retrieve.

#### Returns

`Promise`\<`null` \| `string`\>

A promise that resolves to the value associated with the field or null if not found.

#### Throws

Will throw an error if the hash retrieval fails.

#### Example

```ts
const value = await cache.hget('myHash', 'myField');
```

***

### hset()

> **hset**(`key`, `field`, `value`): `Promise`\<`void`\>

Defined in: [apps/frontend/src/lib/explore/cache/cache.ts:63](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/cache/cache.ts#L63)

Stores a value in a hash in the cache under the specified key and field.

#### Parameters

##### key

`string`

The key of the hash.

##### field

`string`

The field within the hash to store the value.

##### value

`string`

The value to store in the hash.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the value has been set.

#### Throws

Will throw an error if the hash storage fails.

#### Example

```ts
await cache.hset('myHash', 'myField', 'myValue');
```

***

### set()

> **set**(`key`, `value`): `Promise`\<`void`\>

Defined in: [apps/frontend/src/lib/explore/cache/cache.ts:40](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/cache/cache.ts#L40)

Stores a value in the cache with the specified key.

#### Parameters

##### key

`string`

The key under which to store the value.

##### value

`string`

The value to store in the cache.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the value has been set.

#### Throws

Will throw an error if the cache storage fails.

#### Example

```ts
await cache.set('myKey', 'myValue');
```
