[frontend](../wiki/packages) / Sonner

# Sonner

## Remarks

This module serves as an entry point for the Sonner component, which is part of the atoms category in the frontend application.
It re-exports all exports from the `sonner` module, allowing for easier imports in other parts of the application.

The Sonner component is designed to provide a user-friendly interface for notifications and alerts within the application.
By centralizing the exports, it simplifies the import paths for developers and enhances code organization.

Usage of this module is straightforward; simply import from this module to access the Sonner component and its related functionalities.

## Example

```ts
import { Sonner } from 'apps/frontend/src/components/atoms/sonner';

// Using the Sonner component in a React application
const App = () => {
  return (
    <div>
      <Sonner message="This is a notification!" />
    </div>
  );
};
```

## Throws

Throws an error if the `sonner` module cannot be found or if there are issues with the exports.

Important considerations:
- Ensure that the `sonner` module is correctly implemented and exported.
- This module does not contain any additional logic; it solely re-exports the contents of the `sonner` module.
- Be mindful of circular dependencies that may arise if the `sonner` module also attempts to import from this module.

## References

### Toaster

Re-exports [Toaster](../wiki/components.atoms.sonner.sonner.Function.Toaster)
