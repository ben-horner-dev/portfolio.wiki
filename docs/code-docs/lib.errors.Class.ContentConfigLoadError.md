[frontend](../wiki/packages) / [lib/errors](../wiki/lib.errors) / ContentConfigLoadError

# Class: ContentConfigLoadError

Defined in: [apps/frontend/src/lib/errors.ts:30](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/errors.ts#L30)

## Extends

- [`ContentConfigError`](../wiki/lib.errors.Class.ContentConfigError)

## Constructors

### Constructor

> **new ContentConfigLoadError**(`message`, `cause?`): `ContentConfigLoadError`

Defined in: [apps/frontend/src/lib/errors.ts:51](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/errors.ts#L51)

#### Parameters

##### message

`string`

A descriptive message that explains the loading error.

##### cause?

`Error`

An optional parameter that can hold the original error that caused this loading error.

#### Returns

`ContentConfigLoadError`

#### Remarks

The `ContentConfigLoadError` class is a specific error type that extends `ContentConfigError`.
It is thrown when there is an error loading the content configuration, such as a failure to fetch
the configuration from a server or file.

#### Example

```ts
try {
    throw new ContentConfigLoadError("Unable to load content configuration from the server.", new Error("404 Not Found"));
} catch (error) {
    console.error(error.name); // ContentConfigLoadError
    console.error(error.message); // Unable to load content configuration from the server.
    console.error(error.cause); // Error: 404 Not Found
}
```

#### Throws

Throws an error if the message is not a string.

#### Overrides

[`ContentConfigError`](../wiki/lib.errors.Class.ContentConfigError).[`constructor`](../wiki/lib.errors.Class.ContentConfigError#constructor)
