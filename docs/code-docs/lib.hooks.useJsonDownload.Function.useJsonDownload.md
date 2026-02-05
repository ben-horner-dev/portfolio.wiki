[frontend](../wiki/packages) / [lib/hooks/useJsonDownload](../wiki/lib.hooks.useJsonDownload) / useJsonDownload

# Function: useJsonDownload()

> **useJsonDownload**(`options`): `UseJsonDownloadReturn`

Defined in: [lib/hooks/useJsonDownload.ts:76](https://github.com/ben-horner-dev/portfolio/blob/1e927d9acb06dbd68032f6222218883eaa9c022c/apps/frontend/src/lib/hooks/useJsonDownload.ts#L76)

A custom hook that provides functionality to download JSON data as a file.

## Parameters

### options

`UseJsonDownloadOptions` = `{}`

Options for configuring the hook.

## Returns

`UseJsonDownloadReturn`

An object containing the filename, a function to set the filename,
         and a function to download the JSON data.

## Example

```ts
const { filename, setFilename, downloadJson } = useJsonDownload({ defaultFilename: "myData" });

// Set a new filename
setFilename("exportedData");

// Download JSON data
downloadJson({ name: "John Doe", age: 30 });
```

## Remarks

It is important to ensure that the data passed to the `downloadJson` function
can be serialized to JSON. If the data cannot be serialized, an error will be thrown.
