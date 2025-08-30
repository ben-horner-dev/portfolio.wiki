[frontend](../wiki/packages) / [lib/schema](../wiki/lib.schema) / OpenGraphSchema

# Variable: OpenGraphSchema

> `const` **OpenGraphSchema**: `ZodObject`\<\{ `description`: `ZodString`; `images`: `ZodArray`\<`ZodObject`\<\{ `alt`: `ZodString`; `height`: `ZodNumber`; `url`: `ZodString`; `width`: `ZodNumber`; \}, `$strip`\>\>; `locale`: `ZodString`; `siteName`: `ZodString`; `title`: `ZodString`; `type`: `ZodEnum`\<\{ `article`: `"article"`; `book`: `"book"`; `music.album`: `"music.album"`; `music.playlist`: `"music.playlist"`; `music.radio_station`: `"music.radio_station"`; `music.song`: `"music.song"`; `profile`: `"profile"`; `video.episode`: `"video.episode"`; `video.movie`: `"video.movie"`; `video.other`: `"video.other"`; `video.tv_show`: `"video.tv_show"`; `website`: `"website"`; \}\>; `url`: `ZodString`; \}, `$strip`\>

Defined in: [apps/frontend/src/lib/schema.ts:147](https://github.com/benhorner-dev/portfolio/blob/06252b0785a98c989ba75396d0689d624572fa8d/apps/frontend/src/lib/schema.ts#L147)

## Schema

OpenGraphSchema

## Remarks

Represents the schema for Open Graph metadata, which is used to enhance link previews on social media.
It includes title, description, type, URL, site name, images, and locale.
