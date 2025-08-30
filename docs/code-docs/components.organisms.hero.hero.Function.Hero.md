[frontend](../wiki/packages) / [components/organisms/hero/hero](../wiki/components.organisms.hero.hero) / Hero

# Function: Hero()

> **Hero**(`props`): `Element`

Defined in: [apps/frontend/src/components/organisms/hero/hero.tsx:69](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/organisms/hero/hero.tsx#L69)

Renders the Hero component.

## Parameters

### props

`HeroProps`

The properties for the Hero component.

## Returns

`Element`

The rendered Hero component.

## Throws

Throws an error if any of the required props are not provided.

## Example

```ts
// Example usage of the Hero component
import { Hero } from './hero';
import { TypographyH1 } from '@/components/atoms/h1';
import { TypographyP } from '@/components/atoms/p';
import { Button } from '@/components/atoms/button';

const App = () => {
  return (
    <Hero
      header={<TypographyH1>Welcome to Our Website</TypographyH1>}
      body={<TypographyP>Your journey starts here. Explore our features.</TypographyP>}
      cta={<Button>Get Started</Button>}
    />
  );
};
```

## Remarks

Ensure that the `header`, `body`, and `cta` props are provided as valid React elements.
If any of these props are missing, the component may not render correctly or may throw an error.
It is recommended to validate the props before rendering the Hero component to avoid runtime issues.
