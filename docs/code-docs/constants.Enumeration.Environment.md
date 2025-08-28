[frontend](../wiki/packages) / [constants](../wiki/constants) / Environment

# Enumeration: Environment

Defined in: [apps/frontend/src/lib/constants.ts:13](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/constants.ts#L13)

## Enumeration Members

### DEVELOPMENT

> **DEVELOPMENT**: `"development"`

Defined in: [apps/frontend/src/lib/constants.ts:36](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/constants.ts#L36)

Represents the development environment where developers can test and debug
the application. This environment typically includes verbose logging and
debugging tools to facilitate development.

#### Example

```ts
if (currentEnvironment === Environment.DEVELOPMENT) {
    // Enable debugging features
}
```

***

### PREVIEW

> **PREVIEW**: `"preview"`

Defined in: [apps/frontend/src/lib/constants.ts:48](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/constants.ts#L48)

Represents a preview environment, often used for staging or testing
features before they are deployed to production. This environment allows
for final checks and user acceptance testing.

#### Example

```ts
if (currentEnvironment === Environment.PREVIEW) {
    // Run preview-specific checks
}
```

***

### PRODUCTION

> **PRODUCTION**: `"production"`

Defined in: [apps/frontend/src/lib/constants.ts:24](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/constants.ts#L24)

Represents the production environment where the application is live and
accessible to end-users. This environment should have optimizations and
configurations suitable for performance and security.

#### Example

```ts
if (currentEnvironment === Environment.PRODUCTION) {
    // Execute production-specific logic
}
```

***

### TRUE

> **TRUE**: `"true"`

Defined in: [apps/frontend/src/lib/constants.ts:58](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/lib/constants.ts#L58)

Represents a true boolean value as a string. This can be used in scenarios
where a string representation of a boolean is required, such as in configuration
files or API responses.

#### Example

```ts
const isFeatureEnabled = someConfig.enableFeature === Environment.TRUE;
```
