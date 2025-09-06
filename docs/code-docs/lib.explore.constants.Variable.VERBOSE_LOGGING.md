[frontend](../wiki/packages) / [lib/explore/constants](../wiki/lib.explore.constants) / VERBOSE\_LOGGING

# Variable: VERBOSE\_LOGGING

> `const` **VERBOSE\_LOGGING**: `boolean`

Defined in: [apps/frontend/src/lib/explore/constants.ts:292](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/constants.ts#L292)

## Constant

VERBOSE_LOGGING

## Remarks

A constant that determines whether verbose logging is enabled based on
the current environment. It is set to true if the application is running
in production mode.

This can be useful for debugging and monitoring the application behavior
during development versus production.

## Example

```ts
// Check if verbose logging is enabled
if (VERBOSE_LOGGING) {
    console.log("Verbose logging is enabled.");
}
```
