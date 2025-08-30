[frontend](../wiki/packages) / [lib/errors](../wiki/lib.errors) / ContentConfigParseError

# Class: ContentConfigParseError

Defined in: [apps/frontend/src/lib/errors.ts:57](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/errors.ts#L57)

## Extends

- [`ContentConfigError`](../wiki/lib.errors.Class.ContentConfigError)

## Constructors

### Constructor

> **new ContentConfigParseError**(`message`, `cause?`): `ContentConfigParseError`

Defined in: [apps/frontend/src/lib/errors.ts:77](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/errors.ts#L77)

#### Parameters

##### message

`string`

A descriptive message that explains the parsing error.

##### cause?

`Error`

An optional parameter that can hold the original error that caused this parsing error.

#### Returns

`ContentConfigParseError`

#### Remarks

The `ContentConfigParseError` class is a specific error type that extends `ContentConfigError`.
It is thrown when there is an error parsing the content configuration, such as invalid JSON format.

#### Example

```ts
try {
    throw new ContentConfigParseError("Failed to parse content configuration JSON.", new SyntaxError("Unexpected token"));
} catch (error) {
    console.error(error.name); // ContentConfigParseError
    console.error(error.message); // Failed to parse content configuration JSON.
    console.error(error.cause); // SyntaxError: Unexpected token
}
```

#### Throws

Throws an error if the message is not a string.

#### Overrides

[`ContentConfigError`](../wiki/lib.errors.Class.ContentConfigError).[`constructor`](../wiki/lib.errors.Class.ContentConfigError#constructor)
