[frontend](../wiki/packages) / Hero

# Hero

## Remarks

This module serves as an entry point for the Hero component in the application.
It re-exports all the exports from the `hero` module, allowing for a cleaner
import structure in other parts of the application.

The Hero component is typically used to display a prominent section
on a webpage, often containing a call to action, a headline, or an
introductory message. It is designed to capture user attention
and guide them towards key actions.

Usage of this module is straightforward. You can import the Hero
component and its associated types directly from this module.

## Example

```ts
import { Hero } from 'components/organisms/hero';

const App = () => (
  <div>
    <Hero title="Welcome to Our Site!" subtitle="We are glad to have you here." />
  </div>
);
```

## Throws

Throws an error if the Hero component cannot be found
during the import process. This is typically due to incorrect file paths
or missing files.

Important considerations:
- Ensure that the `hero` module is correctly implemented and exported.
- This module does not contain any additional logic; it simply
re-exports the Hero component.
- Be mindful of circular dependencies that may arise if the
`hero` module also attempts to import from this module.

## References

### Hero

Re-exports [Hero](../wiki/components.organisms.hero.hero.Function.Hero)
