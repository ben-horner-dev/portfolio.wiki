[frontend](../wiki/packages) / Tooltip

# Tooltip

## Remarks

This module serves as an entry point for the Tooltip component,
re-exporting everything from the `tooltip` module.
The Tooltip component provides a way to display additional information
when a user hovers over or focuses on an element.

Tooltips are commonly used in user interfaces to enhance usability
by providing context-sensitive help or additional details about
UI elements without cluttering the interface.

This module is part of the Atom components in the frontend application.

## Example

```ts
import { Tooltip } from 'path/to/tooltip';

const MyComponent = () => (
  <Tooltip content="This is a tooltip!">
    <button>Hover over me</button>
  </Tooltip>
);
```

## Throws

Throws an error if the Tooltip component is used
without the required props.

## Important

Consider accessibility practices when using tooltips.
Ensure that tooltips are keyboard navigable and provide
sufficient contrast against the background.

## References

### Tooltip

Re-exports [Tooltip](../wiki/components.atoms.tooltip.tooltip.Function.Tooltip)

***

### TooltipContent

Re-exports [TooltipContent](../wiki/components.atoms.tooltip.tooltip.Function.TooltipContent)

***

### TooltipProvider

Re-exports [TooltipProvider](../wiki/components.atoms.tooltip.tooltip.Function.TooltipProvider)

***

### TooltipTrigger

Re-exports [TooltipTrigger](../wiki/components.atoms.tooltip.tooltip.Function.TooltipTrigger)
