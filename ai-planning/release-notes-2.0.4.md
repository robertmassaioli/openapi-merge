# Release Notes — v2.0.4

**Covers:** changes merged to `main` since `v2.0.3` (`openapi-merge@2.0.3` / `openapi-merge-cli@2.0.3`), through commit `708c85f`.

Both packages are version-locked and release together: `openapi-merge` and
`openapi-merge-cli` both go to `2.0.4`.

## Fixes

- **Nested JSON Pointer references now follow renamed components and paths.**
  References into nested schemas retain their pointer suffix when a component
  is renamed or a path is modified. Escaped JSON Pointer segments (`~1` and
  `~0`) are handled correctly. The fix covers references between declared
  inputs and components pulled in from `externalDocuments`, preventing refs
  from silently targeting the wrong definition or causing a later merge to
  fail ([issue #175](https://github.com/robertmassaioli/openapi-merge/issues/175),
  [PR #180](https://github.com/robertmassaioli/openapi-merge/pull/180),
  [PR #181](https://github.com/robertmassaioli/openapi-merge/pull/181)).

## Dependency updates

- The CLI and documentation site now use `js-yaml@^5.5.0`.
- Development dependencies were refreshed: `eslint@^10.16.0`,
  `@types/node@^26.6.11`, and `@types/lodash@^4.17.28`.
