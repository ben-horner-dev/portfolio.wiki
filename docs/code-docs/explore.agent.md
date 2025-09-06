[frontend](../wiki/packages) / explore.agent

# explore.agent

## Remarks

This module serves as an entry point for the agent-related functionalities
within the explore feature of the application. It re-exports all exports
from the `agent` module, allowing for a cleaner and more organized import
structure in other parts of the application.

The agent module may include various functionalities such as agent creation,
management, and interactions, which are essential for the explore feature.
By consolidating these exports, developers can easily access all agent-related
functionalities from a single module.

## Example

```ts
// Importing all agent functionalities from the explore.agent module
import * as Agent from 'apps/frontend/src/lib/explore/agent';

// Using an agent function
const newAgent = Agent.createAgent({ name: 'Agent Smith' });
console.log(newAgent);
```

## Throws

Throws an error if the agent cannot be created due to invalid parameters.

## References

### agent

Re-exports [agent](../wiki/lib.explore.agent.agent.Function.agent)

***

### createAgentOrchestrator

Re-exports [createAgentOrchestrator](../wiki/lib.explore.agent.agent.Function.createAgentOrchestrator)

***

### formatChatHistory

Re-exports [formatChatHistory](../wiki/lib.explore.agent.agent.Function.formatChatHistory)
