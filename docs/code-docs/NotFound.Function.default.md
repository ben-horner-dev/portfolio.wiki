[frontend](../wiki/packages) / [NotFound](../wiki/NotFound) / default

# Function: default()

> **default**(): `Element`

Defined in: [apps/frontend/src/app/not-found.tsx:45](https://github.com/benhorner-dev/portfolio/blob/c7bb81944d2f63d8ad1aa8f87d06448057334375/apps/frontend/src/app/not-found.tsx#L45)

Renders the NotFound component.

## Returns

`Element`

A JSX element representing the 404 Not Found page.

## Throws

Throws an error if the component fails to render due to a critical issue.

## Example

```ts
// Usage of the NotFound component in a Next.js application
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

The NotFound component includes:
- A background component for styling.
- A header displaying the "404" error code.
- A message indicating that the requested resource could not be found.
- A list of possible causes for the error.
- A link to return to the home page.

Important considerations:
- Ensure that this component is used in the appropriate routing context where a 404 error may occur.
- Customize the styling and content as needed to fit the branding and user experience of your application.
