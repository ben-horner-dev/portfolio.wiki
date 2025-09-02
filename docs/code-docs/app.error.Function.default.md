[frontend](../wiki/packages) / [app/error](../wiki/app.error) / default

# Function: default()

> **default**(): `Element`

Defined in: [apps/frontend/src/app/error.tsx:45](https://github.com/benhorner-dev/portfolio/blob/b70adbd0d7fa7fcbd274964f287a4827077e5e47/apps/frontend/src/app/error.tsx#L45)

Renders the ErrorPage component.

This component serves as a user-friendly error page that informs users of a 500 Internal Server Error.
It includes a background, a terminal-like display of the error message, and suggestions for troubleshooting.
Users can also navigate back to the home page using the provided link.

## Returns

`Element`

The rendered ErrorPage component.

## Throws

Throws an error if the component fails to render due to unexpected issues.

## Example

```ts
// Usage within a Next.js application
import ErrorPage from './error';

function App() {
  return (
    <div>
      <ErrorPage />
    </div>
  );
}
```

## Remarks

Important considerations:
- Ensure that this component is used in the context of error handling within the application.
- Customize the troubleshooting steps as needed to fit the application's context.
- The styling classes used in this component are based on Tailwind CSS; ensure that Tailwind is configured in your project.
