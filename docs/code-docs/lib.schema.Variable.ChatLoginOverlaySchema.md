[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / ChatLoginOverlaySchema

# Variable: ChatLoginOverlaySchema

> `const` **ChatLoginOverlaySchema**: `ZodObject`\<\{ `description`: `ZodString`; `loginButton`: `ZodObject`\<\{ `text`: `ZodString`; \}, `$strip`\>; `title`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:89](https://github.com/benhorner-dev/portfolio/blob/b70adbd0d7fa7fcbd274964f287a4827077e5e47/apps/frontend/src/lib/schema.ts#L89)

Schema for the Chat Login Overlay component.

## Remarks

This schema specifies the structure of the login overlay for the chat,
including a title, description, and a login button with text.

## Returns

The Zod object schema for the Chat Login Overlay.
