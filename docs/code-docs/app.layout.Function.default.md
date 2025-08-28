[frontend](../wiki/packages) / [app/layout](../wiki/app.layout) / default

# Function: default()

> **default**(`props`): `Element`

Defined in: [apps/frontend/src/app/layout.tsx:79](https://github.com/benhorner-dev/portfolio/blob/612fcd6420dbbaf1e67730b55c46bb5f5f65f89d/apps/frontend/src/app/layout.tsx#L79)

RootLayout component that serves as the main layout for the application.

## Parameters

### props

`Readonly`\<\{ `children`: `React.ReactNode`; \}\>

The props for the RootLayout component.

## Returns

`Element`

A JSX element representing the root HTML structure of the application.

## Throws

Throws an error if the children prop is not provided.

## Example

```ts
// Example usage of RootLayout component
export default function App() {
  return (
    <RootLayout>
      <YourComponent />
    </RootLayout>
  );
}
```

## Remarks

The RootLayout component wraps the application in a standard HTML structure,
including the <html> and <body> tags. It applies the configured font styles
and renders any child components passed to it. This component is typically used
at the top level of the application to ensure all pages share the same layout.
