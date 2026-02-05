[frontend](../wiki/packages) / [components/molecules/llmConfigSection/LLMConfigSection](../wiki/components.molecules.llmConfigSection.LLMConfigSection) / LLMConfigSection

# Function: LLMConfigSection()

> **LLMConfigSection**(`props`): `Element`

Defined in: [components/molecules/llmConfigSection/LLMConfigSection.tsx:85](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/molecules/llmConfigSection/LLMConfigSection.tsx#L85)

Renders the LLM configuration section.

## Parameters

### props

`LLMConfigSectionProps`

The properties for the component.

## Returns

`Element`

A JSX element representing the LLM configuration section.

## Throws

Throws an error if the provided LLM index is out of bounds.

## Example

```tsx
const agentConfig: AgentConfig = {
  llms: [
    { provider: 'OpenAI', providerArgs: { temperature: 0.7, maxTokens: 150 } },
    { provider: 'Google', providerArgs: { temperature: 0.5, maxTokens: 100 } },
  ],
};

const editedConfig: AgentConfig = {
  llms: [
    { provider: 'OpenAI', providerArgs: { temperature: 0.7, maxTokens: 150 } },
  ],
};

function handleLLMSelect(index: number) {
  console.log('Selected LLM index:', index);
}

function handleLLMArgChange(key: string, value: unknown) {
  console.log(`Changed ${key} to`, value);
}

<LLMConfigSection
  config={agentConfig}
  editedConfig={editedConfig}
  currentLLMIndex={0}
  onLLMSelect={handleLLMSelect}
  onLLMArgChange={handleLLMArgChange}
/>
```
