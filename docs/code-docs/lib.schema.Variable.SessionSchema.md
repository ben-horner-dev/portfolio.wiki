[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / SessionSchema

# Variable: SessionSchema

> `const` **SessionSchema**: `ZodObject`\<\{ `user`: `ZodPipe`\<`ZodObject`\<\{ `email`: `ZodEmail`; `name`: `ZodOptional`\<`ZodString`\>; `sub`: `ZodString`; \}, `$strip`\>, `ZodTransform`\<\{ `authId`: `string`; `email`: `string`; `name`: `undefined` \| `string`; \}, \{ `email`: `string`; `name?`: `string`; `sub`: `string`; \}\>\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:143](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/schema.ts#L143)
