[frontend](../wiki/packages) / Instrumentation

# Instrumentation

## Remarks

This module is responsible for registering Sentry configurations based on the runtime environment of a Next.js application.
It dynamically imports the appropriate Sentry configuration file depending on whether the application is running in a Node.js or Edge environment.
Additionally, it provides a function to capture request errors using Sentry.

## Variables

- [onRequestError](../wiki/Instrumentation.Variable.onRequestError)

## Functions

- [register](../wiki/Instrumentation.Function.register)
