[frontend](../wiki/packages) / [components/atoms/dialog/dialog](../wiki/components.atoms.dialog.dialog) / DialogOverlay

# Function: DialogOverlay()

> **DialogOverlay**(`className`): `Element`

Defined in: [components/atoms/dialog/dialog.tsx:86](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/components/atoms/dialog/dialog.tsx#L86)

Renders the overlay for the dialog, which is a semi-transparent background that appears behind the dialog content.

## Parameters

### className

`DialogOverlayProps` & `RefAttributes`\<`HTMLDivElement`\>

Additional class names to apply to the overlay.

## Returns

`Element`

A Radix Dialog.Overlay component with the provided props and styles.

## Example

```ts
<DialogOverlay className="custom-overlay" />
```
