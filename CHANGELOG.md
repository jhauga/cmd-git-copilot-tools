# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.1] - 2026-12-31

### Fixed

- `parsePluginMetadata` accepts an Agent Plugins manifest that has no `com.github.awesome-copilot` section and returns an empty `items` list. It was rejected with `missing or invalid "items" array`, so the plugin could not be downloaded with `downloadPlugin`

## [2.1.0] - 2026-10-12

### Added

#### Programmatic API

- Added the `engine/plugin.ts` module, exporting `parsePluginMetadata`, `parsePluginJson`, `getSkippedPluginEntries`, `downloadPlugin`, `KIND_TO_CATEGORY`, `PLUGIN_MANIFEST_PATHS`, `AWESOME_COPILOT_NAMESPACE`, and the `PluginItem`, `PluginItemKind`, `PluginMetadata`, `PluginParseResult`, and `PluginDownloadResult` types
  - `parsePluginJson` reads the manifest from `plugin.json` at the plugin folder root, or from `.github/plugin/plugin.json`
  - `parsePluginMetadata` validates a manifest and normalizes three layouts to one `items` list: Agent Plugins manifests, whose `agents`, `skills`, and `hooks` under `extensions["com.github.awesome-copilot"]` name repository folders; plugin-relative `agents`, `skills`, `instructions`, and `prompts` arrays; and the legacy `items` array
  - `downloadPlugin` writes each listed agent, skill, hook, instruction, and prompt to its own category folder, then copies the plugin's manifest, other top-level files, `agents/`, and `commands/` into `plugins/<id>/`. One failing item is reported without stopping the others, and Copilot extensions are reported as not downloaded
- Added `GitHubApiError`, thrown for every failing GitHub response. It carries `status`, `url`, `rateLimitRemaining`, `rateLimitReset`, and `isRateLimit`
- Added `getFileContentByPath`, `pathExists`, and `listDirectoryTree` to the GitHub module
- Added `configureRequests` and the `RequestOptions` type, which set the request timeout and `allowInsecureEnterpriseCerts` for the process. With the option on, requests to GitHub Enterprise hosts skip certificate validation through an `undici` agent; requests to `github.com` always validate
- Added `resolveCategoryPaths` to the mapping module, returning the repository paths a tool type is listed from
- Added `DownloadOptions.targetName`, the file or folder name written in place of the item name. Separators and `..` are rejected
- Added `downloadDirectory` to the download module, returning the number of files written
- Exported `groupBySource` from the package root

#### Tests

- Added the `plugin` test suite covering manifest discovery, validation of the three manifest layouts, path resolution, id derivation, skipped entries, and item-by-item downloads against a stubbed GitHub API (`--test:plugin`, `npm run test:plugin`)
- Added the `github` test suite covering `GitHubApiError` classification, single-path reads, existence checks, recursive listings, and the enterprise certificate dispatcher (`--test:github`, `npm run test:github`)
- Added a fetch stub for tests (`src/test/stub.ts`) that answers known URLs and returns 404 for every other URL

### Changed

- `cache.clearCategory` clears every path a tool type is listed from, including array mappings and the root, instead of the single key named after the category
- A folder mapping that is an empty or whitespace-only string means the default folder for that tool type. It was read as the repository root
- The command-line tool applies `allowInsecureEnterpriseCerts` from the config file, which was stored but never read
- `undici` is a runtime dependency, kept external to the bundles. The package requires Node.js 18.17 or newer
- The package manifest's `bin` path and `repository.url` use the forms npm writes at publish time

### Fixed

- A 403 response is reported as a rate limit only when `x-ratelimit-remaining` is `0`. A 403 from missing permissions used to read as a rate limit whenever the reset header was present
- `getFileContent` throws `GitHubApiError` on a failing download instead of a plain `Error`
- A request timeout in `getFileContent` is reported with the URL instead of a bare `AbortError`

## [2.0.0] - 2026-10-12

### Added

#### Download Location

- Added the `aiFolder` property, which sets the parent folder downloaded tools are organized under (default: `.github`)
  - Configurable per source, so one repository can download to a different folder than the rest
  - Configurable globally through the config file and the `--set-default` command
- Added the `-f, --folder <path>` option, which sets the A.I. folder for a single run and bypasses every configured default
  - The only place an absolute path is accepted
  - Works with named downloads and with the interactive browser
- Added the `folder=` qualifier to `--set-default`, which saves the default A.I. folder
  - `--set-default folder=.claude` makes `.claude/` the default instead of `.github/`
  - The qualifier is strict: only the exact word `folder` followed by `=` is read as a folder, so `--set-default <url|label>` keeps its original meaning
- Added `AbsoluteFolderPathError`, raised when an absolute path is given to the saved default. Absolute paths are detected in POSIX, Windows drive, UNC, and home-anchored forms on every platform
- Added `--list-source` output for the default A.I. folder and for any source that overrides it

#### Folder Mappings

- Added array values to `folderMappings`, so one category can be read from several folders in a source repository
  - Works for every category: agents, cookbook, hooks, instructions, plugins, prompts, skills, and workflows
  - Folders are searched in the order listed; `"."` or `"/"` in the array is the repository root
  - A root entry does not list the other folders in the same array as tools
  - An empty array lists nothing, the same as `null`
- Added array values to the `--url:` and `--source:` config arguments, such as `--url:skills=[folder-a,folder-b,.]`, including inside bracket syntax (`--source:[skills=[folder-a,folder-b],agents=null]`)

#### Downloads

- Added folder-qualified names to every download option. `--skill folder/name` downloads from that folder only, and `./name` addresses the repository root
- A bare name in a category mapped to an array is looked up in each folder in order, and the first folder that has it wins
- Added `MappedToolNotFoundError`, raised when a name is missing from its mapped folders. The message names the folders searched, or the `folder/name` references where the tool does exist. In a multi-name download it is reported as a notice and the remaining names still download
- Listings, search results, and download messages show array-mapped tools as `folder/name`, ready to pass back to a download option

#### Programmatic API

- Added the `engine/folder.ts` module, exporting `isAbsolutePath`, `normalizeAiFolder`, `resolveAiFolder`, and `resolveCategoryDir`
- Added the `engine/mapping.ts` module, exporting `normalizeMappedFolder`, `getMappedFolders`, `parseToolReference`, `formatToolReference`, `getItemFolder`, `getItemDisplayName`, and the `ToolReference` type
- Added the `DownloadOptions` argument to `downloadItem` and `downloadItemsByName`, carrying `folderOverride` and `configFolder`
- Added `resolveItemsByName` to the download module, which resolves one name or `folder/name` to the items it would download
- Added `setDefaultFolder` to the config module, and the `DEFAULT_AI_FOLDER` constant
- Added the optional `mappedFolder` property to `CopilotItem`, set on items listed from an array mapping

#### Tests

- Added the `folder` test suite covering absolute path detection, folder normalization, resolution precedence, path composition, the `--set-default` qualifier, and the absolute path rejection (`--test:folder`, `npm run test:folder`)
- Added the `mapping` test suite covering folder normalization, array parsing, folder-qualified names, ordered listing, root handling, and name resolution, run offline against a seeded cache (`--test:mapping`, `npm run test:mapping`)
- Added an integration case that downloads into a custom A.I. folder and verifies the destination
- Added config-argument parser cases for array values

### Changed

- Download paths are now resolved at download time rather than read from a fixed table. `DOWNLOAD_PATHS` remains exported and still describes the default `.github` layout
- `FolderMappingValue` now includes `string[]`
- Items listed from an array mapping use their full repository path in `id`, so two folders can hold a tool with the same name
- The invalid config-argument message lists `hooks` as a valid category and describes array values
- The integration test resolves expected download paths the same way the downloader does, so a source with its own `aiFolder` no longer breaks the assertions

#### Documentation

- The README, the engine API guide, and the package description describe the Git Copilot Tools VS Code extension as a consumer of this package's engine
- The engine API guide's editor extension example takes sources from the extension's settings and the token from VS Code sign-in, instead of the command-line tool's config file and token lookup

### Fixed

- The `User-Agent` header sent to the GitHub API reports the package version instead of a hardcoded `1.0.0`
- `loadPermissions` no longer throws `ReferenceError: __BUILD_ID__ is not defined` when the package is imported as a library. The build ID is now defined for the library bundle as well as the CLI bundle
- Engine API guide examples import from the package root. The `cmd-git-copilot-tools/src/...` paths they used are not exposed by the package `exports` map and failed to resolve
- The engine API guide lists the full token lookup order (`GITHUB_TOKEN`, `GH_TOKEN`, the GitHub CLI, then the enterprise token) and the `cookbook` category

## [1.2.0] - 2026-06-12

### Added

#### Categories

- Added `cookbook` category for browsing Copilot cookbook recipes and examples
  - Short label: `ck` (e.g. `--search ck:recipe-name`)
  - Default download path: `.github/cookbook`
- Added `hooks` category for browsing Copilot hook definitions
  - Short label: `h` (e.g. `--search h:hook-name`)
  - Default download path: `.github/hooks`

## [1.1.0] - 2026-03-11

### Changed

#### Configuration

- Added `--url` and `--source` argument syntax for inline source configuration with folder mapping overrides
  - Single mapping: `--url:skills=root` or `--source:plugins="custom/path"`
  - Multiple mappings: `--url:[skills=root,plugins="path"]` or `--source:[a=null,p="path"]`
  - Valid mapping values: folder paths, `"root"`, or `"null"`

#### Search

- Search (`--search`) now respects `--use` and `--url` source specifications, allowing targeted searches against a specific configured source
- Added source header display in search results when querying multiple sources, showing the repository each result set originates from

### Fixed

#### Dependencies

- Replaced deprecated Node.js `url.parse()` with a custom `parseGitHubUrl()` regex-based parser supporting standard GitHub URLs, branch paths, and GitHub Enterprise URLs

## [1.0.0] - 2026-03-10

### Added

#### Command-Line Interface

- Interactive terminal browser with less-like navigation
- Category-based browsing (agents, instructions, plugins, prompts, skills, workflows)
- Real-time search with category-specific filtering (e.g., `/a:agent-name`)
- Smart download system with automatic `.github/` folder organization
- Multi-repository source management (`--source`, `--use`, `--list-source`)
- GitHub authentication support with configurable permissions
- Comprehensive help system (`--help`)

#### Programmatic API

- Full library export from `cmd-git-copilot-tools` package
- TypeScript type definitions (`.d.ts` files with source maps)
- Host-agnostic engine modules (config, github, download, search, cache, permissions)
- Clean import syntax: `import { loadConfig, fetchAllTools } from 'cmd-git-copilot-tools'`

#### Configuration

- JSON config file with multiple source support
- Custom folder mappings for non-standard repository structures
- Configurable cache timeout and log levels
- GitHub Enterprise support with custom base URLs
- Permission management for authentication preferences

#### Testing

- 118 test cases across 7 test suites
- Unit tests for all core modules (search, config, download, cli, permissions, programmatic)
- Full integration test with live GitHub API
- Test logging with `--test:log` support

#### Documentation

- Complete README with CLI and programmatic usage examples
- Engine API reference (`docs/api.md`)
- Configuration guide (`docs/configuration.md`)
- Permission system documentation (`docs/permissions.md`)
- Browser usage guide (`docs/git-copilot-tools-browser.md`)

#### Features
- Smart caching with TTL for improved performance
- Multi-category downloads in a single command
- Extension-optional tool naming (e.g., `--prompt my-prompt` or `--prompt my-prompt.prompt.md`)
- Graceful error handling with helpful notices
- Support for folder-based tools (skills, plugins)
- Rate limit awareness (authenticated: 5,000 req/hr, unauthenticated: 60 req/hr)

### Technical Details

#### Package

- Dual bundle: CLI executable + library export
- CommonJS format for Node.js compatibility
- Node.js ≥18.0.0 requirement
- MIT license
- Package size: 205 KB compressed, 1.1 MB unpacked

#### Dependencies

- Zero runtime dependencies — uses Node.js native `fetch` API

#### Build System

- TypeScript compilation with declaration generation
- ESBuild bundling for both CLI and library
- ESLint for code quality
- Concurrent watch mode for development

### Default Configuration

- Default repository: [github/awesome-copilot](https://github.com/github/awesome-copilot)
- Cache timeout: 1 hour (3,600,000 ms)
- Log level: info
- Check for updates: enabled

[2.1.0]: https://www.npmjs.com/package/cmd-git-copilot-tools/v/2.1.0
[2.0.0]: https://www.npmjs.com/package/cmd-git-copilot-tools/v/2.0.0
[1.2.0]: https://www.npmjs.com/package/cmd-git-copilot-tools/v/1.2.0
[1.1.0]: https://www.npmjs.com/package/cmd-git-copilot-tools/v/1.1.0
[1.0.0]: https://www.npmjs.com/package/cmd-git-copilot-tools/v/1.0.0
