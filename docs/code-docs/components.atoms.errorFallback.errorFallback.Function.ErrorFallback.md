[frontend](../wiki/packages) / [components/atoms/errorFallback/errorFallback](../wiki/components.atoms.errorFallback.errorFallback) / ErrorFallback

# Function: ErrorFallback()

> **ErrorFallback**(`props`): `Element`

Defined in: [apps/frontend/src/components/atoms/errorFallback/errorFallback.tsx:73](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/atoms/errorFallback/errorFallback.tsx#L73)

Renders the ErrorFallback component.

## Parameters

### props

`ErrorFallbackProps`

The properties for the ErrorFallback component.

## Returns

`Element`

The rendered ErrorFallback component.

## Throws

Throws an error if the props are not provided correctly.

## Example

```ts
// Example usage of ErrorFallback component
function App() {
  const [error, setError] = useState<unknown>(null);
  const resetError = () => setError(null);

  if (error) {
    return (
      <ErrorFallback
        error={error}
        componentStack="Component Stack Trace"
        eventId="unique-event-id"
        resetError={resetError}
      />
    );
  }

  return <div>Your main application content here</div>;
}
```

## Remarks

- Ensure that the `resetError` function is properly defined to handle the error reset logic.
- The error details section is only displayed in development mode, which helps keep the production environment clean and user-friendly.
- Consider handling different types of errors to provide more context to the user when necessary.
