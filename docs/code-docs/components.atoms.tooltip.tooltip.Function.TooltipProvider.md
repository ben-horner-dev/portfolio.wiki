[frontend](../wiki/packages) / [components/atoms/tooltip/tooltip](../wiki/components.atoms.tooltip.tooltip) / TooltipProvider

# Function: TooltipProvider()

> **TooltipProvider**(`props`): `Element`

Defined in: [components/atoms/tooltip/tooltip.tsx:31](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/tooltip/tooltip.tsx#L31)

A provider component that wraps the tooltip context.

## Parameters

### props

`TooltipProviderProps`

The properties for the TooltipProvider.

## Returns

`Element`

The rendered TooltipProvider component.

## Throws

Throws an error if the provided props are invalid.

## Example

```ts
<TooltipProvider delayDuration={300}>
  <YourComponent />
</TooltipProvider>
```
