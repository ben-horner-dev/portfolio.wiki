[frontend](../wiki/packages) / Navigation

# Navigation

## Remarks

This module serves as an entry point for all navigation-related components
within the application. It re-exports all exports from the `navigation` module,
allowing for a centralized import of navigation components.

The navigation components are essential for providing users with a way to
navigate through different sections of the application. This includes menus,
links, and any other navigational elements that enhance user experience.

Usage of this module simplifies the import process for navigation components
throughout the application, promoting better organization and maintainability.

## Example

```ts
// Importing all navigation components from the Navigation module
import { Navbar, Sidebar, Footer } from './components/organisms/navigation';

// Using the imported components in a React functional component
const App = () => (
  <div>
    <Navbar />
    <Sidebar />
    <Footer />
  </div>
);
```

## Throws

Throws an error if the navigation module cannot be found.
This may occur if the file structure is altered or if the module is not
properly exported.

## References

### Navigation

Re-exports [Navigation](../wiki/components.organisms.navigation.navigation.Function.Navigation)
