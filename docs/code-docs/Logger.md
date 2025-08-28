[frontend](../wiki/packages) / Logger

# Logger

## Remarks

This module serves as an entry point for the logging functionality in the application.
It re-exports all exports from the `logger` module, allowing for a centralized import
of logging utilities throughout the application.

The logging utilities provided by this module are essential for tracking application
behavior, debugging issues, and monitoring performance. They help developers gain
insights into the application's runtime behavior and facilitate easier troubleshooting.

Usage of this module is straightforward. Simply import the desired logging functions
or classes from this module in your application files.

## Example

```ts
import { logInfo, logError } from './lib/logger';

logInfo('This is an informational message.');
logError('This is an error message.');
```

## Throws

Throws an error if the logger module cannot be found or imported.
This could occur due to misconfiguration in the module resolution settings.
Ensure that the logger module exists and is correctly implemented.

## References

### ClientDevelopmentLogger

Re-exports [ClientDevelopmentLogger](../wiki/lib.logger.logger.Class.ClientDevelopmentLogger)

***

### ClientProductionLogger

Re-exports [ClientProductionLogger](../wiki/lib.logger.logger.Class.ClientProductionLogger)

***

### getLogger

Re-exports [getLogger](../wiki/lib.logger.logger.Function.getLogger)

***

### getPinoLogger

Re-exports [getPinoLogger](../wiki/lib.logger.logger.Function.getPinoLogger)

***

### Logger

Re-exports [Logger](../wiki/lib.logger.logger.Interface.Logger)

***

### LogLevel

Re-exports [LogLevel](../wiki/lib.logger.logger.Enumeration.LogLevel)

***

### ServerDevLogger

Re-exports [ServerDevLogger](../wiki/lib.logger.logger.Class.ServerDevLogger)

***

### ServerProductionLogger

Re-exports [ServerProductionLogger](../wiki/lib.logger.logger.Class.ServerProductionLogger)
