[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / StructuredDataSchema

# Variable: StructuredDataSchema

> `const` **StructuredDataSchema**: `ZodObject`\<\{ `@context`: `ZodString`; `@type`: `ZodString`; `person`: `ZodObject`\<\{ `jobTitle`: `ZodString`; `name`: `ZodString`; `url`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:176](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/schema.ts#L176)

## Schema

StructuredDataSchema

## Remarks

Defines the schema for structured data, which is used to provide additional context to search engines.
It includes context, type, and person details.
