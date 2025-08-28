[frontend](../wiki/packages) / logger

# logger

## Remarks

This module serves as an entry point for the logging functionality within the application.
It re-exports all the exports from the `logger` module, allowing for a centralized import
of logging utilities throughout the application.

The logging functionality is essential for tracking application behavior, debugging,
and monitoring performance. It provides various logging levels (e.g., info, warn, error)
to categorize log messages, making it easier to filter and analyze logs.

Usage of this module is straightforward; simply import the desired logging utilities
from this module in your application files.

## Example

```ts
import { logInfo, logError } from './logger';

logInfo('Application has started successfully.');
try {
    // Some operation that might fail
} catch (error) {
    logError('An error occurred:', error);
}

Important considerations:
- Ensure that logging levels are used appropriately to avoid cluttering logs with
  unnecessary information.
- Be cautious when logging sensitive information to avoid exposing it in logs.
- Consider configuring log output destinations (e.g., console, file, external services)
  based on the environment (development, production).
```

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
