[frontend](../wiki/packages) / [NotFound](../wiki/NotFound) / default

# Function: default()

> **default**(): `Element`

Defined in: [apps/frontend/src/app/not-found.tsx:50](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/app/not-found.tsx#L50)

NotFound component

## Returns

`Element`

A JSX element representing the 404 Not Found page.

## Throws

Throws an error if the component fails to render.

## Example

```ts
// Usage in a Next.js application
import NotFound from './not-found';

function App() {
  return (
    <div>
      <NotFound />
    </div>
  );
}
```

## Remarks

This component includes:
- A background component for visual aesthetics.
- A header displaying "404" to indicate the error code.
- An error message stating that the page was not found.
- A list of possible causes for the error.
- A button that allows users to return to the home page.

Edge Cases:
- Ensure that this component is rendered when a 404 error occurs in the application.
- Consider user experience when navigating back to the home page; provide clear
  instructions or options for further navigation if necessary.
