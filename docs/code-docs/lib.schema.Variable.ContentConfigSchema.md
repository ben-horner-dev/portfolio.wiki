[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / ContentConfigSchema

# Variable: ContentConfigSchema

> `const` **ContentConfigSchema**: `ZodObject`\<\{ `background`: `ZodObject`\<\{ `alt`: `ZodString`; `src`: `ZodString`; \}, `$strip`\>; `chat`: `ZodObject`\<\{ `header`: `ZodObject`\<\{ `subtitle`: `ZodString`; `title`: `ZodString`; \}, `$strip`\>; `input`: `ZodObject`\<\{ `placeholder`: `ZodObject`\<\{ `default`: `ZodString`; `typing`: `ZodString`; \}, `$strip`\>; `sendButton`: `ZodObject`\<\{ `text`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; `messages`: `ZodObject`\<\{ `initial`: `ZodObject`\<\{ `id`: `ZodString`; `quickReplies`: `ZodArray`\<`ZodString`\>; `text`: `ZodString`; \}, `$strip`\>; `placeholder`: `ZodObject`\<\{ `quickReplies`: `ZodArray`\<`ZodString`\>; `text`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; \}, `$strip`\>; `footer`: `ZodObject`\<\{ `description`: `ZodString`; `title`: `ZodString`; \}, `$strip`\>; `hero`: `ZodObject`\<\{ `ctaButton`: `ZodObject`\<\{ `text`: `ZodString`; \}, `$strip`\>; `description`: `ZodString`; `title`: `ZodString`; \}, `$strip`\>; `navigation`: `ZodObject`\<\{ `screenTypes`: `ZodObject`\<\{ `first`: `ZodString`; `footer`: `ZodString`; `middle`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; `seo`: `ZodObject`\<\{ `authors`: `ZodArray`\<`ZodString`\>; `canonical`: `ZodString`; `creator`: `ZodString`; `description`: `ZodString`; `keywords`: `ZodArray`\<`ZodString`\>; `metadataBase`: `ZodString`; `openGraph`: `ZodObject`\<\{ `description`: `ZodString`; `images`: `ZodArray`\<`ZodObject`\<\{ `alt`: `ZodString`; `height`: `ZodNumber`; `url`: `ZodString`; `width`: `ZodNumber`; \}, `$strip`\>\>; `locale`: `ZodString`; `siteName`: `ZodString`; `title`: `ZodString`; `type`: `ZodEnum`\<\{ `article`: `"article"`; `book`: `"book"`; `music.album`: `"music.album"`; `music.playlist`: `"music.playlist"`; `music.radio_station`: `"music.radio_station"`; `music.song`: `"music.song"`; `profile`: `"profile"`; `video.episode`: `"video.episode"`; `video.movie`: `"video.movie"`; `video.other`: `"video.other"`; `video.tv_show`: `"video.tv_show"`; `website`: `"website"`; \}\>; `url`: `ZodString`; \}, `$strip`\>; `publisher`: `ZodString`; `robots`: `ZodString`; `structuredData`: `ZodObject`\<\{ `@context`: `ZodString`; `@type`: `ZodString`; `person`: `ZodObject`\<\{ `jobTitle`: `ZodString`; `name`: `ZodString`; `url`: `ZodString`; \}, `$strip`\>; \}, `$strip`\>; `title`: `ZodString`; \}, `$strip`\>; `socials`: `ZodArray`\<`ZodObject`\<\{ `alt`: `ZodString`; `href`: `ZodURL`; `key`: `ZodString`; `src`: `ZodString`; \}, `$strip`\>\>; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:211](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/schema.ts#L211)

## Schema

ContentConfigSchema

## Remarks

Combines various content-related schemas into a single configuration schema for the application.
This includes background, hero, chat, footer, socials, navigation, and SEO data.
