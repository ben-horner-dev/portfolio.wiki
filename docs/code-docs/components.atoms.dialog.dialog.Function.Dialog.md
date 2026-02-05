[frontend](../wiki/packages) / [components/atoms/dialog/dialog](../wiki/components.atoms.dialog.dialog) / Dialog

# Function: Dialog()

> **Dialog**(`props`): `Element`

Defined in: [components/atoms/dialog/dialog.tsx:31](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/dialog/dialog.tsx#L31)

Renders the main dialog component.

## Parameters

### props

`DialogProps`

Props for the dialog component, which are passed to the Radix Dialog.Root.

## Returns

`Element`

A Radix Dialog.Root component with the provided props.

## Example

```ts
<Dialog open={isOpen} onOpenChange={setIsOpen}>
  <DialogContent>
    <DialogTitle>Dialog Title</DialogTitle>
    <DialogDescription>This is a description of the dialog.</DialogDescription>
  </DialogContent>
</Dialog>
```
