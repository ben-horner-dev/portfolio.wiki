[frontend](../wiki/packages) / [components/atoms/mermaidDiagram/mermaidDiagram](../wiki/components.atoms.mermaidDiagram.mermaidDiagram) / MermaidDiagram

# Function: MermaidDiagram()

> **MermaidDiagram**(`props`): `Element`

Defined in: [components/atoms/mermaidDiagram/mermaidDiagram.tsx:86](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/mermaidDiagram/mermaidDiagram.tsx#L86)

Renders a Mermaid diagram based on the provided chart definition.

## Parameters

### props

`MermaidDiagramProps`

The properties for the MermaidDiagram component.

## Returns

`Element`

A JSX element representing the Mermaid diagram or a message
indicating that no diagram is available.

## Throws

Will not throw errors, but will not render a diagram if the chart
string is empty or invalid.

## Example

```ts
// Example usage of the MermaidDiagram component
import { MermaidDiagram } from './MermaidDiagram';

function App() {
  const chartDefinition = `
    graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
  `;

  return (
    <div>
      <h1>My Diagram</h1>
      <MermaidDiagram chart={chartDefinition} />
    </div>
  );
}
```

## Remarks

The component uses the `useEffect` hook to render the diagram whenever the
`chart` prop changes. If the `chart` prop is an empty string, a message
indicating that no diagram is available will be displayed instead of the
diagram.

Important considerations:
- Ensure that the `chart` prop contains valid Mermaid syntax to avoid rendering
issues.
- The component uses a reference to a div element to manage the Mermaid rendering.
- The `className` prop can be used to apply custom styles, but ensure that it
does not conflict with the default styles applied by the component.
