[frontend](../wiki/packages) / Slider

# Slider

## Remarks

This module serves as an entry point for the Slider component,
allowing for easy import and usage throughout the application.
The Slider component is designed to provide a customizable and
interactive slider UI element that can be used for selecting
values within a specified range.

The Slider component is particularly useful in forms,
settings, and any interface where users need to select
a value from a continuous range.

This module re-exports all exports from the `slider` file.

## Example

```ts
import { Slider } from 'path/to/slider';

const App = () => {
  return (
    <div>
      <h1>Select a Value</h1>
      <Slider min={0} max={100} step={1} onChange={(value) => console.log(value)} />
    </div>
  );
};
```

## Throws

Throws an error if the Slider component is used
with invalid props, such as non-numeric min/max values.

## See

[Slider](../wiki/components.atoms.slider.slider.Function.Slider) for more detailed information on the component's
properties and methods.

## References

### Slider

Re-exports [Slider](../wiki/components.atoms.slider.slider.Function.Slider)
