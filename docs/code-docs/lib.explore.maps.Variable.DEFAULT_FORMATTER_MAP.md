[frontend](../wiki/packages) / [lib/explore/maps](../wiki/lib.explore.maps) / DEFAULT\_FORMATTER\_MAP

# Variable: DEFAULT\_FORMATTER\_MAP

> `const` **DEFAULT\_FORMATTER\_MAP**: `Record`\<`string`, [`AnswerFormatter`](../wiki/lib.explore.types.TypeAlias.AnswerFormatter)\>

Defined in: [apps/frontend/src/lib/explore/maps.ts:57](https://github.com/benhorner-dev/portfolio/blob/5c5653ac34746da33d80d6d66c975943a53413a8/apps/frontend/src/lib/explore/maps.ts#L57)

A mapping of default answer formatters used in the application.

## Constant

## Remarks

This map allows for easy retrieval of answer formatters based on their names.
The default formatters include:
- `default`: The standard answer formatter.
- `thoughtless`: A formatter that processes answers without deep analysis.
