[frontend](../wiki/packages) / BackgroundImage

# BackgroundImage

## Remarks

This module serves as an entry point for the BackgroundImage component.
It re-exports all exports from the `backgroundImage` module, allowing for
a streamlined import process in other parts of the application.

The BackgroundImage component is designed to provide a flexible way to
display background images in various parts of the application, ensuring
that images are handled efficiently and responsively.

This module is part of the atoms category of components, which are the
smallest building blocks of the UI.

## Example

```ts
// Importing the BackgroundImage component from this module
import { BackgroundImage } from 'components/atoms/backgroundImage';

// Using the BackgroundImage component in a React component
const MyComponent = () => (
  <BackgroundImage src="path/to/image.jpg" alt="Description of image" />
);
```

## See

[BackgroundImage](../wiki/components.atoms.backgroundImage.backgroundImage.Function.BackgroundImage) for more details on the component's API and usage.

## References

### BackgroundImage

Re-exports [BackgroundImage](../wiki/components.atoms.backgroundImage.backgroundImage.Function.BackgroundImage)
