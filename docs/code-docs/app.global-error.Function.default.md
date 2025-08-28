[frontend](../wiki/packages) / [app/global-error](../wiki/app.global-error) / default

# Function: default()

> **default**(`props`): `Element`

Defined in: [apps/frontend/src/app/global-error.tsx:55](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/app/global-error.tsx#L55)

GlobalError component that captures and reports errors to Sentry and displays a fallback error page.

## Parameters

### props

`GlobalErrorProps`

The properties for the component.

## Returns

`Element`

A JSX element that renders an HTML structure with a fallback error page.

## Throws

Throws an error if the provided error object is not valid.

## Example

```ts
// Example usage of GlobalError component
function App() {
  const error = new Error("Something went wrong!");
  return <GlobalError error={error} />;
}
```

## Remarks

The component uses the `useEffect` hook to capture the error when the component mounts.
It is important to ensure that the error object passed to this component is valid and
contains the necessary information for Sentry to log it effectively.

Edge cases to consider:
- If the error object does not contain a valid message or stack trace, Sentry may not log
  useful information. Ensure that the error object is properly constructed before passing it.
- This component is designed to be used in a client-side context; ensure that it is not
  rendered on the server side to avoid issues with Sentry initialization.
