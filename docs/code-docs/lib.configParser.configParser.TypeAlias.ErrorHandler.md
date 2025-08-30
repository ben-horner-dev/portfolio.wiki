[frontend](../wiki/packages) / [lib/configParser/configParser](../wiki/lib.configParser.configParser) / ErrorHandler

# Type Alias: ErrorHandler()

> **ErrorHandler** = (`error`, `context`) => `never`

Defined in: [apps/frontend/src/lib/configParser/configParser.ts:18](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/configParser/configParser.ts#L18)

A type representing an error handler function.
This function is called when the parsing of raw data fails.

## Parameters

### error

`unknown`

The error that occurred during parsing.

### context

An object containing the schema and the raw data that was being parsed.

#### rawData

`unknown`

#### schema

`z.ZodTypeAny`

## Returns

`never`

Never, as this function should handle the error and not return a value.
