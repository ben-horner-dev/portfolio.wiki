[frontend](../wiki/packages) / [lib/configLoader/configLoader](../wiki/lib.configLoader.configLoader) / ConfigLoadErrorHandler

# Type Alias: ConfigLoadErrorHandler()

> **ConfigLoadErrorHandler** = (`error`, `context`) => `never`

Defined in: [apps/frontend/src/lib/configLoader/configLoader.ts:18](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/configLoader/configLoader.ts#L18)

A function type that defines the signature for handling configuration load errors.

## Parameters

### error

`unknown`

The error encountered during the loading process, which can be of any type.

### context

An object containing context information about the error, including the path of the config file.

#### configPath

`string`

## Returns

`never`

This function should never return, as it is expected to handle the error appropriately, potentially terminating the process.
