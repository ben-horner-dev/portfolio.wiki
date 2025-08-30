[frontend](../wiki/packages) / Fallback

# Fallback

## Remarks

The `Fallback` component is a simple React functional component that serves as a placeholder
while content is being loaded. It provides a visually appealing loading state to enhance user experience.
This component is particularly useful in scenarios where data fetching or processing might take some time,
allowing users to understand that content is on its way.

The design includes a backdrop blur effect and a loading message, which can be customized further
based on application requirements.

## Example

```ts
// Basic usage of the Fallback component
import { Fallback } from './components/atoms/fallback/fallback';

function App() {
    const isLoading = true; // Assume this is determined by some data fetching logic

    return (
        <div>
            {isLoading ? <Fallback /> : <Content />}
        </div>
    );
}
```

## Throws

This component does not throw errors under normal circumstances.
However, if there are issues with rendering (e.g., invalid props), React will throw an error.

## Important

Considerations:
- Ensure that the surrounding layout can accommodate the loading state without causing layout shifts.
- You may want to customize the loading message or styles to better fit your application's theme.
- The `Fallback` component should be used in conjunction with a loading state management strategy
  to provide a seamless user experience.

## Functions

- [Fallback](../wiki/Fallback.Function.Fallback)
