[frontend](../wiki/packages) / SocialLink

# SocialLink

## Remarks

This module exports the `SocialLink` component, which is used to render social media links in the application.
The `SocialLink` component is designed to provide a consistent way to display links to various social media platforms,
enhancing the user interface and improving accessibility.

The component can be customized with different props to suit various design requirements.

This module serves as a central point for importing the `SocialLink` component throughout the application.

## Example

```ts
// Importing the SocialLink component
import { SocialLink } from 'components/atoms/socialLink';

// Using the SocialLink component in a React component
const MyComponent = () => (
  <div>
    <SocialLink platform="twitter" url="https://twitter.com/example" />
    <SocialLink platform="facebook" url="https://facebook.com/example" />
  </div>
);
```

## Throws

Throws an error if the platform is not recognized.

## References

### SocialLink

Re-exports [SocialLink](../wiki/components.atoms.socialLink.socialLink.Function.SocialLink)
