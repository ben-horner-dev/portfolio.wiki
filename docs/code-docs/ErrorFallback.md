[frontend](../wiki/packages) / ErrorFallback

# ErrorFallback

## Remarks

This module serves as an entry point for the ErrorFallback component, which is designed to provide a user-friendly interface
when an error occurs in the application. It allows developers to handle errors gracefully and present a fallback UI to users.

The ErrorFallback component can be utilized in various parts of the application where error handling is necessary,
ensuring a consistent user experience even in the face of unexpected issues.

This module re-exports everything from the `errorFallback` file, making it easier to import the component from a single location.

## Example

```ts
import { ErrorFallback } from 'components/atoms/errorFallback';

function App() {
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <YourComponent />
    </ErrorBoundary>
  );
}
```

## Throws

Throws an error if the underlying `errorFallback` module cannot be found or imported.

## See

./errorFallback for the detailed implementation of the ErrorFallback component.

## References

### ErrorFallback

Re-exports [ErrorFallback](../wiki/components.atoms.errorFallback.errorFallback.Function.ErrorFallback)
