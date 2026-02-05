[frontend](../wiki/packages) / [components/atoms/dialog/dialog](../wiki/components.atoms.dialog.dialog) / DialogContent

# Function: DialogContent()

> **DialogContent**(`className`): `Element`

Defined in: [components/atoms/dialog/dialog.tsx:116](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/dialog/dialog.tsx#L116)

Renders the content of the dialog, including an optional close button.

## Parameters

### className

`DialogContentProps` & `RefAttributes`\<`HTMLDivElement`\> & `object`

Additional class names to apply to the content.

## Returns

`Element`

A Radix Dialog.Content component with the provided props and styles.

## Throws

Will throw an error if children are not provided.

## Example

```ts
<DialogContent showCloseButton={true}>
  <p>This is the dialog content.</p>
</DialogContent>
```
