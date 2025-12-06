[frontend](../wiki/packages) / [Socials](../wiki/Socials) / Socials

# Function: Socials()

> **Socials**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/socials/socials.tsx:59](https://github.com/benhorner-dev/portfolio/blob/1be3dd2a67cd61bda60a1ebb1a97c88fe46ffcf5/apps/frontend/src/components/molecules/socials/socials.tsx#L59)

The Socials component renders a collection of social media links.

## Parameters

### props

`SocialsProps`

The properties for the component.

## Returns

`Element`

A JSX element containing a responsive layout of social media links.

## Throws

Throws an error if the `links` prop is not provided or is not an array.

## Example

```ts
// Example usage of the Socials component
import { Socials } from './path/to/Socials';
import { SocialLink } from '@/components/atoms/socialLink';

const socialLinks = (
  <>
    <SocialLink href="https://twitter.com" label="Twitter" />
    <SocialLink href="https://facebook.com" label="Facebook" />
    <SocialLink href="https://instagram.com" label="Instagram" />
  </>
);

function App() {
  return (
    <div>
      <h1>Welcome to My Website</h1>
      <Socials links={socialLinks} />
    </div>
  );
}
```

## Remarks

- Ensure that each `SocialLink` component passed to the `links` prop has a valid `href` and `label` to ensure proper rendering.
- The component uses a flexbox layout to arrange the links, which provides a responsive design suitable for various screen sizes.
- If the `links` prop is empty or not provided, the component will render nothing. Consider providing a fallback UI if necessary.
