[frontend](../wiki/packages) / [components/molecules/chatHeader/chatHeader](../wiki/components.molecules.chatHeader.chatHeader) / ChatHeader

# Function: ChatHeader()

> **ChatHeader**(`props`): `Element`

Defined in: [apps/frontend/src/components/molecules/chatHeader/chatHeader.tsx:63](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/components/molecules/chatHeader/chatHeader.tsx#L63)

Renders a chat header with a title and a subtitle.

## Parameters

### props

`ChatHeaderProps`

The properties for the ChatHeader component.

## Returns

`Element`

A JSX element representing the chat header.

## Throws

Throws an error if the title or subtitle is not provided as a valid React element.

## Example

```ts
// Example usage of the ChatHeader component
import { ChatHeader } from './ChatHeader';
import { TypographyH2 } from '@/components/atoms/h2';
import { TypographyP } from '@/components/atoms/p';

function App() {
  return (
    <ChatHeader
      title={<TypographyH2>Chat with Support</TypographyH2>}
      subtitle={<TypographyP>We're here to help you!</TypographyP>}
    />
  );
}
```

## Remarks

Ensure that the `title` and `subtitle` props are valid React elements of the specified types.
If they are not, the component may not render correctly or may throw an error.

It is recommended to use this component within a larger chat interface to maintain consistency
in styling and user experience.
