[frontend](../wiki/packages) / [NavigationButton](../wiki/NavigationButton) / NavigationButton

# Function: NavigationButton()

> **NavigationButton**(`props`): `Element`

Defined in: [apps/frontend/src/components/atoms/navigationButton/navigationButton.tsx:53](https://github.com/benhorner-dev/portfolio/blob/af2ddbb226fd14be3a20367a65dcb7bf9766a0c1/apps/frontend/src/components/atoms/navigationButton/navigationButton.tsx#L53)

Renders a navigation button that links to the specified URL.

## Parameters

### props

`NavigationButtonProps`

The properties for the navigation button.

## Returns

`Element`

A JSX element representing the navigation button.

## Throws

Throws an error if the `href` prop is not a valid URL.

## Example

```ts
// Example usage of the NavigationButton component
<NavigationButton href="https://www.example.com" text="Visit Example" />
```

## Remarks

- Ensure that the `href` prop is a valid URL to prevent navigation errors.
- The button is styled with Tailwind CSS classes for a consistent look and feel.
- The button includes hover effects to enhance user experience.
