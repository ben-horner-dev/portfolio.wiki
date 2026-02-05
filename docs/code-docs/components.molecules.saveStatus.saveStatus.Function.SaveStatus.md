[frontend](../wiki/packages) / [components/molecules/saveStatus/saveStatus](../wiki/components.molecules.saveStatus.saveStatus) / SaveStatus

# Function: SaveStatus()

> **SaveStatus**(`props`): `Element` \| `null`

Defined in: [components/molecules/saveStatus/saveStatus.tsx:93](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/saveStatus/saveStatus.tsx#L93)

SaveStatus component that displays the current save status and an optional message.

## Parameters

### props

`SaveStatusProps`

The properties for the component.

## Returns

`Element` \| `null`

A JSX element representing the save status or null if the status is idle and no message is provided.

## Throws

Will not throw any exceptions, but will return null if the status is "idle" and no message is provided.

## Example

```ts
// Basic usage of SaveStatus component
<SaveStatus status="success" />

// Usage with a custom message
<SaveStatus status="error" message="Unable to save your changes." />

// Usage with additional styling
<SaveStatus status="local-dev" className="my-custom-class" />
```
