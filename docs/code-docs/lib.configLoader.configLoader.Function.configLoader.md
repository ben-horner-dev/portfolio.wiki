[frontend](../wiki/packages) / [lib/configLoader/configLoader](../wiki/lib.configLoader.configLoader) / configLoader

# Function: configLoader()

> **configLoader**(`configPath`, `onError`): `unknown`

Defined in: [apps/frontend/src/lib/configLoader/configLoader.ts:51](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/configLoader/configLoader.ts#L51)

Loads a JSON configuration file from the specified path.

This function attempts to read a configuration file from the filesystem and parse it as JSON.
If successful, it returns the parsed configuration object. If an error occurs during reading
or parsing, the provided error handler is called with the error and the context of the operation.

## Parameters

### configPath

`string`

The path to the configuration file that needs to be loaded.

### onError

[`ConfigLoadErrorHandler`](../wiki/lib.configLoader.configLoader.TypeAlias.ConfigLoadErrorHandler)

A callback function that handles errors encountered during the loading process.

## Returns

`unknown`

The parsed configuration object if successful; otherwise, it invokes the error handler.

## Throws

Will invoke the error handler if the file cannot be read or parsed.

## Example

```ts
const configPath = './config.json';
const config = configLoader(configPath, (error, context) => {
    console.error(`Failed to load config from ${context.configPath}:`, error);
    process.exit(1); // Exit the process with an error code
});
console.log('Loaded config:', config);
```

## Remarks

- Ensure that the specified configPath points to a valid JSON file.
- The error handler should be designed to handle various types of errors, including file not found,
  permission issues, and JSON parsing errors.
- This function is synchronous and will block the event loop while reading the file.
