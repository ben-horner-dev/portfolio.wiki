[frontend](../wiki/packages) / Templates

# Templates

## Remarks

This module serves as an entry point for the screen templates in the frontend application.
It re-exports all exports from the `screen` module, allowing for a cleaner and more organized
import structure in other parts of the application.

The purpose of this module is to simplify the import process for developers, enabling them
to access all screen-related components and utilities from a single location.

Usage of this module is straightforward; simply import from the `templates` directory to
access the screen functionalities.

## Example

```ts
// Importing all screen components from the templates module
import * as ScreenTemplates from 'apps/frontend/src/components/templates/screen';

// Using a specific screen component
const MyScreen = ScreenTemplates.MyScreenComponent;
```

## Throws

Throws an error if there are issues with the underlying screen module.
This could occur if the module does not exist or fails to export the expected components.

## References

### Screen

Re-exports [Screen](../wiki/components.templates.screen.screen.Function.Screen)
