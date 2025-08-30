[frontend](../wiki/packages) / HeroCTA

# HeroCTA

## Remarks

This module exports the `HeroCTA` component, which is designed to serve as a call-to-action
section in a user interface. The `HeroCTA` component is typically used in landing pages or
promotional sections where user engagement is crucial.

The `HeroCTA` component can be customized with various props to fit different use cases
and design requirements. It is essential for enhancing user interaction and guiding users
towards specific actions, such as signing up, learning more, or making a purchase.

## Example

```tsx
import { HeroCTA } from './components/molecules/heroCTA';

const App = () => (
  <div>
    <HeroCTA
      title="Join Us Today!"
      description="Sign up now to get exclusive offers."
      buttonText="Get Started"
      onClick={() => console.log('Button clicked!')}
    />
  </div>
);
```

## Throws

Throws an error if the required props are not provided.

Important considerations:
- Ensure that the `onClick` function is provided to handle user interactions.
- Customize the `title`, `description`, and `buttonText` props to match the context
  of your application.
- Be mindful of accessibility practices when implementing the `HeroCTA` component.

## References

### HeroCTA

Re-exports [HeroCTA](../wiki/components.molecules.heroCTA.heroCTA.Function.HeroCTA)
