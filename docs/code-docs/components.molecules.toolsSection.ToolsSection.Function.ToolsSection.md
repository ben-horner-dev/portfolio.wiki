[frontend](../wiki/packages) / [components/molecules/toolsSection/ToolsSection](../wiki/components.molecules.toolsSection.ToolsSection) / ToolsSection

# Function: ToolsSection()

> **ToolsSection**(`props`): `Element`

Defined in: [components/molecules/toolsSection/ToolsSection.tsx:69](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/toolsSection/ToolsSection.tsx#L69)

Renders the ToolsSection component.

This component displays a list of selected tools, allows users to add new tools from a dropdown menu,
and provides functionality to remove selected tools. It is styled to fit within a card-like UI.

## Parameters

### props

`ToolsSectionProps`

The properties for the ToolsSection component.

## Returns

`Element`

The rendered ToolsSection component.

## Throws

Throws an error if the props are not correctly provided.

## Example

```ts
const availableTools = [
  { name: 'Tool A' },
  { name: 'Tool B' },
  { name: 'Tool C' }
];

const selectedTools = [
  { name: 'Tool A' }
];

const handleAddTool = (toolName: string) => {
  console.log(`Adding tool: ${toolName}`);
};

const handleRemoveTool = (toolName: string) => {
  console.log(`Removing tool: ${toolName}`);
};

<ToolsSection
  availableTools={availableTools}
  selectedTools={selectedTools}
  onAddTool={handleAddTool}
  onRemoveTool={handleRemoveTool}
  heading="Manage Your Tools"
/>
```
