[frontend](../wiki/packages) / [components/atoms/tooltip/tooltip](../wiki/components.atoms.tooltip.tooltip) / TooltipContent

# Function: TooltipContent()

> **TooltipContent**(`props`): `Element`

Defined in: [components/atoms/tooltip/tooltip.tsx:104](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/tooltip/tooltip.tsx#L104)

The content component of the tooltip, which displays the actual tooltip text and any additional elements.

## Parameters

### props

`TooltipContentProps` & `RefAttributes`\<`HTMLDivElement`\>

The properties for the TooltipContent.

## Returns

`Element`

The rendered TooltipContent component.

## Throws

Throws an error if the provided props are invalid.

## Example

```ts
<TooltipContent className="custom-class" sideOffset={10}>
  This is the tooltip content.
</TooltipContent>
```
