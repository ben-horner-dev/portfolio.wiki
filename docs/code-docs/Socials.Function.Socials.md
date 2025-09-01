[frontend](../wiki/packages) / [Socials](../wiki/Socials) / Socials

# Function: Socials()

> **Socials**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/socials/socials.tsx:60](https://github.com/benhorner-dev/portfolio/blob/af2ddbb226fd14be3a20367a65dcb7bf9766a0c1/apps/frontend/src/components/molecules/socials/socials.tsx#L60)

Renders a list of social media links.

## Parameters

### props

`SocialsProps`

The props for the component.

## Returns

`Element`

A JSX element representing the social links layout.

## Throws

Throws an error if the `links` prop is not provided or is not an array.

## Example

```ts
// Example usage of the Socials component
import { Socials } from './Socials';
import { SocialLink } from '@/components/atoms/socialLink';

const socialLinks = [
  <SocialLink key="facebook" platform="Facebook" url="https://facebook.com" />,
  <SocialLink key="twitter" platform="Twitter" url="https://twitter.com" />,
  <SocialLink key="instagram" platform="Instagram" url="https://instagram.com" />,
];

function App() {
  return (
    <div>
      <h1>Follow Us</h1>
      <Socials links={socialLinks} />
    </div>
  );
}
```

## Remarks

Ensure that each `SocialLink` component has a unique `key` prop to help React identify which items have changed, are added, or are removed.
This is important for performance optimization and avoiding potential issues with component state.

Edge Cases:
- If the `links` prop is an empty array, the component will render an empty div.
- If the `links` prop is not an array or is omitted, an error will be thrown.
