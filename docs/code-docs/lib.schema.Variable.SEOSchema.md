[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / SEOSchema

# Variable: SEOSchema

> `const` **SEOSchema**: `ZodObject`\<\{ `authors`: `ZodArray`\<`ZodString`\>; `canonical`: `ZodString`; `creator`: `ZodString`; `description`: `ZodString`; `keywords`: `ZodArray`\<`ZodString`\>; `metadataBase`: `ZodString`; `openGraph`: `ZodObject`\<\{ `description`: `ZodString`; `images`: `ZodArray`\<`ZodObject`\<\{ `alt`: `ZodString`; `height`: `ZodNumber`; `url`: `ZodString`; `width`: `ZodNumber`; \}, `$strip`\>\>; `locale`: `ZodString`; `siteName`: `ZodString`; `title`: `ZodString`; `type`: `ZodEnum`\<\{ `article`: `"article"`; `book`: `"book"`; `music.album`: `"music.album"`; `music.playlist`: `"music.playlist"`; `music.radio_station`: `"music.radio_station"`; `music.song`: `"music.song"`; `profile`: `"profile"`; `video.episode`: `"video.episode"`; `video.movie`: `"video.movie"`; `video.other`: `"video.other"`; `video.tv_show`: `"video.tv_show"`; `website`: `"website"`; \}\>; `url`: `ZodString`; \}, `$strip`\>; `publisher`: `ZodString`; `robots`: `ZodString`; `structuredData`: `ZodObject`\<\{ `@context`: `ZodString`; `@type`: `ZodString`; `person`: `ZodObject`\<\{ `jobTitle`: `ZodString`; `name`: `ZodString`; `url`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; `title`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:191](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/schema.ts#L191)

## Schema

SEOSchema

## Remarks

Represents the schema for SEO metadata, including title, description, keywords, authors, and Open Graph data.
