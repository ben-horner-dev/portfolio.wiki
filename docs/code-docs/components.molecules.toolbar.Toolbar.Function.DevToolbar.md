[frontend](../wiki/packages) / [components/molecules/toolbar/Toolbar](../wiki/components.molecules.toolbar.Toolbar) / DevToolbar

# Function: DevToolbar()

> **DevToolbar**(): `Element` \| `null`

Defined in: [components/molecules/toolbar/Toolbar.tsx:61](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/toolbar/Toolbar.tsx#L61)

A React component that renders the Vercel Toolbar if the application is running in a local development
environment.

## Returns

`Element` \| `null`

Returns the VercelToolbar component if in development mode, otherwise null.

## Throws

Throws an error if the VercelToolbar component fails to render.

## Remarks

This component utilizes the `useIsDevLocal` hook to determine whether it should render the Vercel Toolbar.
It is designed to enhance the development experience by providing quick access to various development tools
when working locally.

## Example

```ts
// Usage in a React component
function App() {
  return (
    <div>
      <h1>My Application</h1>
      <DevToolbar />
    </div>
  );
}
```

## Important

Considerations:
- Ensure that the application is being served from localhost for the toolbar to appear.
- The Vercel Toolbar is only intended for development purposes and should not be used in production environments.
