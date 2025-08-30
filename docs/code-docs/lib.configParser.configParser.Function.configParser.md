[frontend](../wiki/packages) / [lib/configParser/configParser](../wiki/lib.configParser.configParser) / configParser

# Function: configParser()

> **configParser**\<`T`\>(`schema`, `rawData`, `onError`): `output`\<`T`\>

Defined in: [apps/frontend/src/lib/configParser/configParser.ts:63](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/configParser/configParser.ts#L63)

Parses the given raw data using the provided Zod schema.
If the parsing fails, it invokes the provided error handler.

## Type Parameters

### T

`T` *extends* `ZodType`\<`unknown`, `unknown`, `$ZodTypeInternals`\<`unknown`, `unknown`\>\>

## Parameters

### schema

`T`

A Zod schema used to validate the raw data.

### rawData

`unknown`

The raw data that needs to be parsed and validated.

### onError

[`ErrorHandler`](../wiki/lib.configParser.configParser.TypeAlias.ErrorHandler)

A custom error handler that is called when parsing fails.

## Returns

`output`\<`T`\>

The parsed and validated data, inferred from the Zod schema.

## Throws

Will not throw errors directly, but instead calls the onError function.

## Example

```ts
import { z } from 'zod';
import { configParser, ErrorHandler } from './configParser';

const schema = z.object({
  name: z.string(),
  age: z.number().min(0),
});

const rawData = {
  name: 'John Doe',
  age: 30,
};

const handleError: ErrorHandler = (error, context) => {
  console.error('Parsing error:', error);
  console.error('Schema:', context.schema);
  console.error('Raw data:', context.rawData);
  // Handle the error appropriately, e.g., throw an error or return a default value
  throw new Error('Invalid configuration data');
};

const parsedData = configParser(schema, rawData, handleError);
console.log(parsedData); // { name: 'John Doe', age: 30 }
```

## Remarks

- Ensure that the schema is correctly defined to match the expected structure of the raw data.
- The error handler should be robust enough to handle various error scenarios, including validation errors and unexpected data types.
- This function is particularly useful in applications where configuration data is received from external sources and needs to be validated before use.
