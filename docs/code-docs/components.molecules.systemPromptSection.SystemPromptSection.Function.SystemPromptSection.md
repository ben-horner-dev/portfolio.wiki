[frontend](../wiki/packages) / [components/molecules/systemPromptSection/SystemPromptSection](../wiki/components.molecules.systemPromptSection.SystemPromptSection) / SystemPromptSection

# Function: SystemPromptSection()

> **SystemPromptSection**(`props`): `Element`

Defined in: [components/molecules/systemPromptSection/SystemPromptSection.tsx:58](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/systemPromptSection/SystemPromptSection.tsx#L58)

A component that renders a section for inputting a system prompt.

## Parameters

### props

`SystemPromptSectionProps`

The properties for the component.

## Returns

`Element`

A JSX element representing the system prompt input section.

## Throws

Throws an error if the `onChange` prop is not provided or is not a function.

## Example

```ts
// Example usage of the SystemPromptSection component
import { SystemPromptSection } from './SystemPromptSection';

function App() {
  const [prompt, setPrompt] = useState("Default system prompt");

  return (
    <SystemPromptSection
      value={prompt}
      onChange={(newPrompt) => setPrompt(newPrompt)}
    />
  );
}
```
