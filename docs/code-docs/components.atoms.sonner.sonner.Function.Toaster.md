[frontend](../wiki/packages) / [components/atoms/sonner/sonner](../wiki/components.atoms.sonner.sonner) / Toaster

# Function: Toaster()

> **Toaster**(`props`): `Element`

Defined in: [components/atoms/sonner/sonner.tsx:75](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/sonner/sonner.tsx#L75)

The `Toaster` component renders a themed toast notification system.

## Parameters

### props

`ToasterProps`

The properties to customize the `Sonner` toaster component.

## Returns

`Element`

A JSX element representing the toast notification system.

## Throws

Will not throw any errors, but improper usage of props may lead to unexpected behavior.

## Examples

```ts
// Rendering the Toaster with default settings
<Toaster />
```

```ts
// Rendering the Toaster with custom duration and position
<Toaster position="bottom-left" duration={3000} />
```
