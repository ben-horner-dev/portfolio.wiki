[frontend](../wiki/packages) / [components/molecules/thoughts/thoughts](../wiki/components.molecules.thoughts.thoughts) / Thoughts

# Function: Thoughts()

> **Thoughts**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/thoughts/thoughts.tsx:56](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/components/molecules/thoughts/thoughts.tsx#L56)

Renders a list of thoughts in an accordion format.

## Parameters

### props

`ThoughtsProps`

The properties for the Thoughts component.

## Returns

`Element`

The rendered Thoughts component.

## Throws

Throws an error if the thoughts array is empty.

## Example

```ts
// Example usage of the Thoughts component
const thoughts = ["Thought 1", "Thought 2", "Thought 3"];
const message = { id: "msg-1", content: "Hello, world!" };

<Thoughts thoughts={thoughts} message={message} />
```

## Remarks

- Ensure that the `thoughts` prop is not empty; otherwise, the component may not render any meaningful content.
- The `message` prop should be a valid `ChatMessage` object to ensure proper identification of thoughts.
