[frontend](../wiki/packages) / [lib/explore/schema](../wiki/lib.explore.schema) / ToolConfigSchema

# Variable: ToolConfigSchema

> `const` **ToolConfigSchema**: `ZodObject`\<\{ `config`: `ZodOptional`\<`ZodNullable`\<`ZodRecord`\<`ZodString`, `ZodAny`\>\>\>; `description`: `ZodString`; `name`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/explore/schema.ts:42](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/schema.ts#L42)

Schema for tool configuration.

## Remarks

This schema validates the configuration of tools that can be used within the application.
Each tool must have a name and description, and may include additional configuration options.

## Param

The name of the tool.

## Param

A brief description of the tool's functionality.

## Param

Additional configuration options for the tool, or null if not applicable.
