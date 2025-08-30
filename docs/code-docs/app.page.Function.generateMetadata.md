[frontend](../wiki/packages) / [app/page](../wiki/app.page) / generateMetadata

# Function: generateMetadata()

> **generateMetadata**(): `Promise`\<`Metadata`\>

Defined in: [apps/frontend/src/app/page.tsx:44](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/app/page.tsx#L44)

Generates metadata for the home page.

## Returns

`Promise`\<`Metadata`\>

A promise that resolves to an object containing
the metadata for the home page, including SEO-related information.

## Throws

Throws an error if fetching the content configuration fails.

## Example

```ts
const metadata = await generateMetadata();
console.log(metadata.title); // Outputs the title from the content configuration.
```
