[frontend](../wiki/packages) / [lib/explore/cache/cache](../wiki/lib.explore.cache.cache) / getCache

# Function: getCache()

> **getCache**(): `Promise`\<[`Cache`](../wiki/lib.explore.cache.cache.Interface.Cache)\>

Defined in: [apps/frontend/src/lib/explore/cache/cache.ts:174](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/cache/cache.ts#L174)

Retrieves the appropriate cache implementation based on the current environment.

## Returns

`Promise`\<[`Cache`](../wiki/lib.explore.cache.cache.Interface.Cache)\>

A promise that resolves to an instance of the Cache interface.

## Throws

Will throw an error if the environment variable REDIS_URL is not set in development.

## Example

```ts
const cache = await getCache();
await cache.set('myKey', 'myValue');
const value = await cache.get('myKey');
```
