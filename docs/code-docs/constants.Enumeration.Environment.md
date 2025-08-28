[frontend](../wiki/packages) / [constants](../wiki/constants) / Environment

# Enumeration: Environment

Defined in: [apps/frontend/src/lib/constants.ts:13](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/constants.ts#L13)

## Enumeration Members

### DEVELOPMENT

> **DEVELOPMENT**: `"development"`

Defined in: [apps/frontend/src/lib/constants.ts:31](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/constants.ts#L31)

Represents the development environment.

This environment is used during the development phase of the application.
It may include debugging tools and features that are not present in
production. Developers can test new features and changes here before
moving them to production.

***

### PREVIEW

> **PREVIEW**: `"preview"`

Defined in: [apps/frontend/src/lib/constants.ts:41](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/constants.ts#L41)

Represents the preview environment.

This environment is typically used for testing new features before
they are released to production. It allows stakeholders to review
changes and provide feedback. This environment may closely mimic
production but is not intended for end users.

***

### PRODUCTION

> **PRODUCTION**: `"production"`

Defined in: [apps/frontend/src/lib/constants.ts:21](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/constants.ts#L21)

Represents the production environment.

In this environment, the application is live and accessible to users.
It is optimized for performance and stability.
Use this environment to deploy the final version of your application.

***

### TRUE

> **TRUE**: `"true"`

Defined in: [apps/frontend/src/lib/constants.ts:51](https://github.com/benhorner-dev/portfolio/blob/25600719b9ff60b70840c52db86af488ed1ccf4f/apps/frontend/src/lib/constants.ts#L51)

Represents a boolean true value as a string.

This value can be used in scenarios where a string representation
of a boolean is required. It is important to note that this value
is not an environment in the traditional sense but may be used
in specific configurations or flags within the application.
