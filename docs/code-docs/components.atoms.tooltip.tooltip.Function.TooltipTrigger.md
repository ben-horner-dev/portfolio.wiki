[frontend](../wiki/packages) / [components/atoms/tooltip/tooltip](../wiki/components.atoms.tooltip.tooltip) / TooltipTrigger

# Function: TooltipTrigger()

> **TooltipTrigger**(`props`): `Element`

Defined in: [components/atoms/tooltip/tooltip.tsx:80](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/tooltip/tooltip.tsx#L80)

A trigger component for the tooltip, which can be any element that activates the tooltip.

## Parameters

### props

`TooltipTriggerProps` & `RefAttributes`\<`HTMLButtonElement`\>

The properties for the TooltipTrigger.

## Returns

`Element`

The rendered TooltipTrigger component.

## Throws

Throws an error if the provided props are invalid.

## Example

```ts
<TooltipTrigger>
  Hover over me
</TooltipTrigger>
```
