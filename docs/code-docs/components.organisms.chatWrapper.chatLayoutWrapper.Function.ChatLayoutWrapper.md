[frontend](../wiki/packages) / [components/organisms/chatWrapper/chatLayoutWrapper](../wiki/components.organisms.chatWrapper.chatLayoutWrapper) / ChatLayoutWrapper

# Function: ChatLayoutWrapper()

> **ChatLayoutWrapper**(`props`): `Element`

Defined in: [components/organisms/chatWrapper/chatLayoutWrapper.tsx:85](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/organisms/chatWrapper/chatLayoutWrapper.tsx#L85)

Renders the ChatLayoutWrapper component.

## Parameters

### props

`ChatLayoutWrapperProps`

The properties for the ChatLayoutWrapper component.

## Returns

`Element`

A JSX element representing the chat layout with optional configuration and evaluation panels.

## Throws

Will not throw any errors, but may render differently based on the provided props.

## Example

```tsx
<ChatLayoutWrapper
  chatComponent={<ChatComponent />}
  agentConfig={agentConfig}
  configId="12345"
  evaluatorId="evaluator1"
  showEvaluation={true}
/>
```

## Remarks

The layout is responsive and adjusts based on the `showPanels` state from the chat store.
When `showPanels` is true, the configuration and evaluation panels are displayed alongside the chat component.
The layout also includes spacers for mobile views to ensure proper snapping behavior.

Important considerations:
- Ensure that the `chatComponent` prop is a valid React node.
- The `agentConfig` must conform to the expected structure defined by the `AgentConfig` type.
- The `showEvaluation` prop can be set to false if the evaluation form is not needed.
