[frontend](../wiki/packages) / [lib/getContentConfig](../wiki/lib.getContentConfig) / getContentConfig

# Variable: getContentConfig()

> `const` **getContentConfig**: () => `Promise`\<\{ `background`: \{ `alt`: `string`; `src`: `string`; \}; `chat`: \{ `header`: \{ `subtitle`: `string`; `title`: `string`; \}; `input`: \{ `placeholder`: \{ `default`: `string`; `typing`: `string`; \}; `sendButton`: \{ `text`: `string`; \}; \}; `messages`: \{ `initial`: \{ `id`: `string`; `quickReplies`: `string`[]; `text`: `string`; \}; `placeholder`: \{ `quickReplies`: `string`[]; `text`: `string`; \}; \}; \}; `footer`: \{ `description`: `string`; `title`: `string`; \}; `hero`: \{ `ctaButton`: \{ `text`: `string`; \}; `description`: `string`; `title`: `string`; \}; `navigation`: \{ `screenTypes`: \{ `first`: `string`; `footer`: `string`; `middle`: `string`; \}; \}; `seo`: \{ `authors`: `string`[]; `canonical`: `string`; `creator`: `string`; `description`: `string`; `keywords`: `string`[]; `metadataBase`: `string`; `openGraph`: \{ `description`: `string`; `images`: `object`[]; `locale`: `string`; `siteName`: `string`; `title`: `string`; `type`: `"article"` \| `"website"` \| `"book"` \| `"profile"` \| `"music.song"` \| `"music.album"` \| `"music.playlist"` \| `"music.radio_station"` \| `"video.movie"` \| `"video.episode"` \| `"video.tv_show"` \| `"video.other"`; `url`: `string`; \}; `publisher`: `string`; `robots`: `string`; `structuredData`: \{ `@context`: `string`; `@type`: `string`; `person`: \{ `jobTitle`: `string`; `name`: `string`; `url`: `string`; \}; \}; `title`: `string`; \}; `socials`: `object`[]; \}\>

Defined in: [apps/frontend/src/lib/getContentConfig.ts:56](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/getContentConfig.ts#L56)

Retrieves the content configuration by loading it from a specified path and
parsing it according to a predefined schema. This function is cached for
performance optimization.

## Returns

`Promise`\<\{ `background`: \{ `alt`: `string`; `src`: `string`; \}; `chat`: \{ `header`: \{ `subtitle`: `string`; `title`: `string`; \}; `input`: \{ `placeholder`: \{ `default`: `string`; `typing`: `string`; \}; `sendButton`: \{ `text`: `string`; \}; \}; `messages`: \{ `initial`: \{ `id`: `string`; `quickReplies`: `string`[]; `text`: `string`; \}; `placeholder`: \{ `quickReplies`: `string`[]; `text`: `string`; \}; \}; \}; `footer`: \{ `description`: `string`; `title`: `string`; \}; `hero`: \{ `ctaButton`: \{ `text`: `string`; \}; `description`: `string`; `title`: `string`; \}; `navigation`: \{ `screenTypes`: \{ `first`: `string`; `footer`: `string`; `middle`: `string`; \}; \}; `seo`: \{ `authors`: `string`[]; `canonical`: `string`; `creator`: `string`; `description`: `string`; `keywords`: `string`[]; `metadataBase`: `string`; `openGraph`: \{ `description`: `string`; `images`: `object`[]; `locale`: `string`; `siteName`: `string`; `title`: `string`; `type`: `"article"` \| `"website"` \| `"book"` \| `"profile"` \| `"music.song"` \| `"music.album"` \| `"music.playlist"` \| `"music.radio_station"` \| `"video.movie"` \| `"video.episode"` \| `"video.tv_show"` \| `"video.other"`; `url`: `string`; \}; `publisher`: `string`; `robots`: `string`; `structuredData`: \{ `@context`: `string`; `@type`: `string`; `person`: \{ `jobTitle`: `string`; `name`: `string`; `url`: `string`; \}; \}; `title`: `string`; \}; `socials`: `object`[]; \}\>

A promise that resolves to the parsed content configuration.

## Throws

Thrown if the `CONTENT_CONFIG_PATH` environment variable is not set.

## Throws

Thrown if there is an error loading the configuration file.

## Throws

Thrown if there is an error parsing the loaded configuration.

## Example

```ts
// Usage example:
async function loadConfig() {
  try {
    const config = await getContentConfig();
    console.log("Content Config:", config);
  } catch (error) {
    console.error("Error loading content config:", error);
  }
}
```

## Remarks

Important considerations:
- Ensure that the `CONTENT_CONFIG_PATH` environment variable is correctly set
  to the path of the configuration file before calling this function.
- The function is designed to throw specific errors for different failure cases,
  which can be caught and handled appropriately in the calling code.
- The caching mechanism is provided by `unstable_cache`, which may change in future
  versions of Next.js. Keep this in mind when upgrading dependencies.
