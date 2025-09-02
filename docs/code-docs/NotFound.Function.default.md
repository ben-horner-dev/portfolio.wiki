[frontend](../wiki/packages) / [NotFound](../wiki/NotFound) / default

# Function: default()

> **default**(): `Element`

Defined in: [apps/frontend/src/app/not-found.tsx:53](https://github.com/benhorner-dev/portfolio/blob/b70adbd0d7fa7fcbd274964f287a4827077e5e47/apps/frontend/src/app/not-found.tsx#L53)

Renders the NotFound component.

## Returns

`Element`

The rendered NotFound component.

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

This component utilizes Tailwind CSS for styling and animations. It features:
- A background component for visual consistency.
- A header displaying "404" to indicate the error code.
- A message informing the user that the requested resource could not be found.
- A list of possible causes for the error, enhancing user understanding.
- A link to return to the home page, providing a clear navigation path.

Important Considerations:
- Ensure that this component is properly integrated into your routing logic
  to handle unmatched routes effectively.
- Customize the styling and messages as needed to fit your application's
  branding and user experience.
