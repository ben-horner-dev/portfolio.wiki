[frontend](../wiki/packages) / [flags](../wiki/flags) / chatEvalFlag

# Variable: chatEvalFlag

> `const` **chatEvalFlag**: `Flag`\<`boolean`, `PostHogEntities`\>

Defined in: [apps/frontend/src/flags.ts:75](https://github.com/benhorner-dev/portfolio/blob/ba76e48a87c32bb87746d3835369953cd7a2ff39/apps/frontend/src/flags.ts#L75)

Feature flag for chat evaluation.

This flag determines whether the chat evaluation feature is enabled for the user.
It utilizes the PostHog adapter to check the feature's status based on the user's identification.
The default value is set to false, meaning the feature is disabled unless explicitly enabled.

## Example

```ts
const isChatEvalEnabled = chatEvalFlag.isEnabled();
console.log(isChatEvalEnabled); // true or false based on the feature flag status
```
