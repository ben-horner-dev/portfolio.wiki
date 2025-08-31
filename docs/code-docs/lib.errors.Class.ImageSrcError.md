[frontend](../wiki/packages) / [lib/errors](../wiki/lib.errors) / ImageSrcError

# Class: ImageSrcError

Defined in: [apps/frontend/src/lib/errors.ts:91](https://github.com/benhorner-dev/portfolio/blob/263a9e0545839ca4fd4b808347c76122b4d46116/apps/frontend/src/lib/errors.ts#L91)

## Extends

- [`ContentConfigError`](../wiki/lib.errors.Class.ContentConfigError)

## Constructors

### Constructor

> **new ImageSrcError**(`message`): `ImageSrcError`

Defined in: [apps/frontend/src/lib/errors.ts:112](https://github.com/benhorner-dev/portfolio/blob/263a9e0545839ca4fd4b808347c76122b4d46116/apps/frontend/src/lib/errors.ts#L112)

#### Parameters

##### message

`string`

A descriptive message that explains the image source error.

#### Returns

`ImageSrcError`

#### Remarks

The `ImageSrcError` class is a specialized error type that extends `ContentConfigError`.
It is used to indicate errors related to image source configurations.

This class provides a specific context for errors that arise when dealing with image sources,
making it easier to identify and handle such errors in the application.

#### Throws

Throws an error if the message is not provided.

#### Example

```ts
try {
    throw new ImageSrcError("Invalid image source URL");
} catch (error) {
    console.error(error.name); // "ImageSrcError"
    console.error(error.message); // "Invalid image source URL"
}
```

#### Overrides

[`ContentConfigError`](../wiki/lib.errors.Class.ContentConfigError).[`constructor`](../wiki/lib.errors.Class.ContentConfigError#constructor)
