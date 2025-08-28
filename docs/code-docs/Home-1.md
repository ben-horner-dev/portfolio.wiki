[frontend](../wiki/packages) / Home

# Home

## Remarks

This module exports the Home component, which serves as the main entry point
for the application. It is designed to render a simple greeting message.

The Home component is typically used in the root of the application to provide
users with an initial view upon loading the application.

This component is a functional component that returns a JSX element.

## Example

```ts
// Usage of the Home component in an application
import Home from './path/to/Home';

function App() {
    return (
        <div>
            <Home />
        </div>
    );
}
```

## Throws

This component does not throw any errors under normal circumstances.
However, if there are issues with rendering or if the environment does not support
JSX, an error may occur.

## Functions

- [default](../wiki/Home.Function.default)
