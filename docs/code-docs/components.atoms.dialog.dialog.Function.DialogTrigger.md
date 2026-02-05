[frontend](../wiki/packages) / [components/atoms/dialog/dialog](../wiki/components.atoms.dialog.dialog) / DialogTrigger

# Function: DialogTrigger()

> **DialogTrigger**(`props`): `Element`

Defined in: [components/atoms/dialog/dialog.tsx:47](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/dialog/dialog.tsx#L47)

Renders a trigger button for opening the dialog.

## Parameters

### props

`DialogTriggerProps` & `RefAttributes`\<`HTMLButtonElement`\>

Props for the dialog trigger component, which are passed to the Radix Dialog.Trigger.

## Returns

`Element`

A Radix Dialog.Trigger component with the provided props.

## Example

```ts
<DialogTrigger>
  <Button>Open Dialog</Button>
</DialogTrigger>
```
