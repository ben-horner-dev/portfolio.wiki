[frontend](../wiki/packages) / [lib/utils](../wiki/lib.utils) / getImageSrc

# Function: getImageSrc()

> **getImageSrc**(`src`): `object`

Defined in: [apps/frontend/src/lib/utils.ts:62](https://github.com/benhorner-dev/portfolio/blob/263a9e0545839ca4fd4b808347c76122b4d46116/apps/frontend/src/lib/utils.ts#L62)

Retrieves the image source based on the provided image source key.

This function maps predefined image source constants to their respective image imports.
If the provided source does not match any of the predefined constants, an error is thrown.
This is useful for dynamically loading images based on application state or props.

## Parameters

### src

`string`

A string representing the image source key. It should match one of the keys defined in `ImageSrc`.

## Returns

`object`

The imported image corresponding to the provided source key.

## Throws

Throws an error if the provided source key does not match any known image sources.

## Examples

```ts
const heroImageSrc = getImageSrc(ImageSrc.HERO);
// heroImageSrc will be the imported hero image
```

```ts
const unknownImageSrc = getImageSrc('UNKNOWN_SOURCE'); // This will throw an ImageSrcError
```

## Remarks

Ensure that the provided `src` parameter matches one of the constants defined in `ImageSrc`.
This function is designed to throw an error for any invalid source, which should be handled
appropriately in the application to avoid runtime crashes.
