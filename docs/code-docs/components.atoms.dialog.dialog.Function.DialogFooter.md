[frontend](../wiki/packages) / [components/atoms/dialog/dialog](../wiki/components.atoms.dialog.dialog) / DialogFooter

# Function: DialogFooter()

> **DialogFooter**(`className`): `Element`

Defined in: [components/atoms/dialog/dialog.tsx:188](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/dialog/dialog.tsx#L188)

Renders the footer of the dialog, including an optional close button.

## Parameters

### className

`ClassAttributes`\<`HTMLDivElement`\> & `HTMLAttributes`\<`HTMLDivElement`\> & `object`

Additional class names to apply to the footer.

## Returns

`Element`

A div element styled as the dialog footer.

## Example

```ts
<DialogFooter showCloseButton={true}>
  <Button>Save Changes</Button>
</DialogFooter>
```
