[frontend](../wiki/packages) / [Socials](../wiki/Socials-1) / Socials

# Function: Socials()

> **Socials**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/socials/socials.tsx:57](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/molecules/socials/socials.tsx#L57)

Renders a list of social media links.

The `Socials` component takes an array of `SocialLink` components and displays them in a flex container.
The layout is responsive, adjusting from a column layout on small screens to a row layout on larger screens.

## Parameters

### props

`SocialsProps`

The properties for the component.

## Returns

`Element`

A JSX element representing the social links.

## Throws

Throws an error if the `links` prop is not provided or is not an array.

## Example

```ts
// Example usage of the Socials component
import { Socials } from './Socials';
import { SocialLink } from '@/components/atoms/socialLink';

const socialLinks = (
  <>
    <SocialLink url="https://twitter.com" icon="twitter" />
    <SocialLink url="https://facebook.com" icon="facebook" />
    <SocialLink url="https://instagram.com" icon="instagram" />
  </>
);

function App() {
  return (
    <div>
      <h1>Connect with us!</h1>
      <Socials links={socialLinks} />
    </div>
  );
}
```
