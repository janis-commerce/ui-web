# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.10.0] - 2026-12-09

### Added

- **Icon** A `star_outline` icon, the outline version of `star_flat`, to show an unselected state with the same shape and position at the same size

## [2.9.0] - 2026-10-26

### Changed

- **Internal** Upgraded Storybook from 6.4 to 10, so `yarn storybook` and `yarn storybook-web-docs` run on Node 22 without the `--openssl-legacy-provider` workaround
- **Internal** The Storybook preview now loads `regenerator-runtime` itself, since Storybook 10 no longer provides it and stories of components using `async` code (DiagramCanvas, Map) failed to render without it

## [2.8.0] - 2026-10-23

### Changed

- `Callout` now accepts a `className` and forwards extra props to its container, so it can be extended with styled-components without losing its own class names

## [2.7.0] - 2026-10-22

### Added

- A `Callout` component to show info, warning or error notices, with an optional close button [JMV-4149](https://janiscommerce.atlassian.net/browse/JMV-4149)
- The `secondaryBluePressed` color (`#D2DFF5`) is now available in the palette [JMV-4149](https://janiscommerce.atlassian.net/browse/JMV-4149)

## [2.6.0] - 2026-09-03

### Added

- A diagram can now mount centered on its nodes at an exact zoom level via `config.initialZoom`, instead of only the auto-calculated framing of `fitViewOnMount`, so a consumer can open every diagram at the same reading scale regardless of how many nodes it has [JMV-4098](https://janiscommerce.atlassian.net/browse/JMV-4098)
- The zoom range a user can reach by scroll, pinch or the zoom buttons is now configurable through `config.minZoom`/`config.maxZoom`, defaulting to `0.5`/`2`; an invalid range (either bound `<= 0`, or `maxZoom` not greater than `minZoom` once resolved against the defaults) falls back to those defaults and warns in development instead of leaving the diagram at an unusable zoom [JMV-4098](https://janiscommerce.atlassian.net/browse/JMV-4098)
- A consumer can now place its own controls inside the `DiagramCanvas` control bar through `additionalControls`, passing any already-built React node — a button, a `Switch`, a `Checkbox` — rendered untouched in a group visually separated from the native zoom, fit and lock controls, so an action that belongs to the diagram no longer has to live in a separate toolbar outside the canvas [JMV-4097](https://janiscommerce.atlassian.net/browse/JMV-4097)

### Changed

- The `DiagramCanvas` control bar now uses `ui-web`'s own icons and styles instead of React Flow's defaults, and every button carries a fixed English `aria-label` and `title`, so the controls read as part of the design system and are reachable by screen reader and on hover [JMV-4097](https://janiscommerce.atlassian.net/browse/JMV-4097)

### Fixed

- A diagram mounted as read-only no longer offers the lock toggle that let the user turn dragging, connecting and selection back on, so `config.readOnly` can no longer be undone from the control bar [JMV-4097](https://janiscommerce.atlassian.net/browse/JMV-4097)

## [2.5.0] - 2026-08-05

### Changed

- Update `connection` icon path [JMV-4087](https://janiscommerce.atlassian.net/browse/JMV-4087)

## [2.4.0] - 2026-07-30

### Added

- Add `connection` icon [JMV-4087](https://janiscommerce.atlassian.net/browse/JMV-4087)
- Add `warehouse_cdock` icon [JMV-4087](https://janiscommerce.atlassian.net/browse/JMV-4087)

## [2.3.0] - 2026-07-29

### Changed

- Migrate development and CI toolchain from Node 14 to Node 22; minimum supported Node for consumers raised to `>=18.0.0`
- Storybook now runs on Node 22 via `--openssl-legacy-provider` in the `storybook` scripts

### Removed

- Dead `build:icons` script and its IcoMoon source (`scripts/`), unused since the `src/` reorganization
- `node-releases` resolution, only needed to keep the old Node 14 CI working

## [2.2.0] - 2026-07-21

### Added

- New icons: arrow_long_double, arrow_long_left, arrow_long_right [JMV-4087](https://janiscommerce.atlassian.net/browse/JMV-4087)

## [2.1.0] - 2026-07-03

### Added

- `DiagramCanvas` imperative ref method `deleteElements({ nodes, edges })` so consumers can delete elements from their own controls through React Flow — deletion goes through `onBeforeDelete` and emits removes via `onNodesChange`/`onEdgesChange`, same as keyboard delete

## [2.0.0] - 2026-07-02

### Changed

- **BREAKING** `DiagramCanvas` `onNodeClick` now receives `{ id, type, data }` (was `(id, data)`) and `onEdgeClick` now receives `{ id, data }` (was `(id, data)`)
- **BREAKING** `DiagramCanvas` `onReconnect` now receives `{ id, source, target, sourceHandle, targetHandle }` (was `(id, { source, target })`), preserving the connection handles
- `DiagramCanvas` `onBeforeDelete` now receives sanitized domain objects `{ nodes: [{ id, type, data }], edges: [{ id, data }] }` instead of raw React Flow objects

### Added

- `DiagramCanvas` `onBeforeDelete` can now return `{ nodes, edges }` to delete only a subset of the selection (selective deletion), in addition to `true`/`false`
- `DiagramCanvas` `config.fitViewOnMount` (default `true`) to fit the whole diagram into view on mount without animation

## [1.12.0] - 2026-06-26

### Changed

- `DiagramCanvas` edge arrows now inherit their color from the edge `style.stroke` (removed `color` from `arrowStart`/`arrowEnd`); added optional `size` (default 20)
- Render node handles above the node content without `z-index` to prevent the connection arrow from being clipped
- Moved shared PropTypes shapes to their own modules (`DiagramNodeShape` in `Node.js`, edge shapes in `Edge.js`)
- Split `DiagramCanvas` stories into themed files (Overview, Interactions, Nodes, Edges, Ref API) with shared meta, shapes and styles

## [1.11.0] - 2026-06-25

### Added

- `DiagramCanvas` component: controlled model with custom nodes, configurable edges, edit mode, node resize, delete confirmation via `onBeforeDelete`, external selection actions via `onSelectionChange`, and imperative zoom/selection API [JMV-4083](https://janiscommerce.atlassian.net/browse/JMV-4083)

### Fixed

- Add css build for rollup and custom plugin to include files for react-flow
- Pin `node-releases` to `2.0.19` via `resolutions` to keep the build installable on Node 14 (newer `browserslist` pulled `node-releases@2.0.48`, which requires Node >= 18)

## [1.10.0] - 2026-06-05

### Added

- New icons: apparel, backpack, shoe [JMV-4078](https://janiscommerce.atlassian.net/browse/JMV-4078)

## [1.9.0] - 2026-04-14

### Added

- ErrorBoundary component story

### Changed

- ErrorBoundary component to consolidate it and use it from outside
- errorContent prop renamed to errorComponent

### Removed

- default value using prop types in DefaultError component

## [1.8.0] - 2026-02-03

### Added:

- brush icon

## [1.7.0] - 2026-01-12

### Added

- ref to wrapper element in Collapse component
- data-is-opened attribute to handle Collapse opening and closing states dynamically

### Changed

- Refactored collapseState useMemo to include data-is-opened attribute updates in expandStart and collapseEnd handlers
- Removed isOpen prop from styled.Wrapper and styled.HeaderWrapper components in favor of data-is-opened attribute

## [1.6.0] - 2025-11-28

### Added

- npm-publish-beta workflow for pre-release tags (_-beta_, _-alpha_, _-rc_)

### Changed

- Webpack 5 compatibility: added explicit `require` mapping in package.json exports field
- Peer dependencies: updated React/React-DOM to support `^16.8.0 || ^17.0.0 || ^18.0.0`
- package.json: added `module` field for better tree-shaking support
- package.json exports: now provides both `import` (ESM) and `require` (CommonJS) mappings
- rollup config: dist/package.json now includes `module` and `exports` fields for consistency
- GitHub Actions workflows: updated Node.js versions from 12.x/14.x (EOL) to 18.x/20.x (LTS)
- GitHub Actions: updated all action versions from v1/v2 to v4
- GitHub Actions: added yarn cache to improve CI/CD performance
- react-collapsed: now bundled within ui-web to prevent version conflicts with consuming projects
- rollup config: excludes bundled dependencies from dist/package.json

### Fixed

- react-collapsed dependency: moved from peerDependencies to dependencies and bundled to avoid version conflicts
- Package structure: removed duplicate package.json generation in dist folder to avoid conflicts when publishing
- Error optional chain with plugins
- Add mjs extension in plugins

## [1.5.0] - 2025-11-27

- Added `chevron_down` and `chevron_up` icons as available options for Collapse component toggle icons

## [1.5.0-beta.8] - 2025-11-26

### Changed

- Node version reverted from 20 to 14 to maintain compatibility with projects not yet migrated

## [1.5.0-beta.7] - 2025-11-26

### Fixed

- Package structure: removed duplicate package.json generation in dist folder to avoid conflicts when publishing

## [1.5.0-beta.6] - 2025-11-26

### Fixed

- react-collapsed dependency: restored as regular dependency to ensure consuming projects have access to the library

## [1.5.0-beta.5] - 2025-11-20

### Changed

- Node version from 14 to 20

## [1.5.0-beta.4] - 2025-11-20

### Fixed

- Add mjs extension in plugins

## [1.5.0-beta.3] - 2025-11-20

### Fixed

- Error optional chain with plugins

## [1.5.0-beta.2] - 2025-11-14

### Fixed

- react-collapsed dependency conflict: moved from peerDependencies to dependencies and bundled to avoid version conflicts with consuming projects

### Changed

- react-collapsed: now bundled within ui-web to prevent conflicts with projects using different versions (v3.x vs v4.x)
- rollup config: excludes bundled dependencies (react-collapsed) from dist/package.json

## [1.5.0-beta.1] - 2025-11-14

### Fixed

- Webpack 5 compatibility: added explicit `require` mapping in package.json exports field
- Peer dependencies version conflicts: updated React/React-DOM to support `^16.8.0 || ^17.0.0 || ^18.0.0` (previously `>= 17.x` syntax was invalid)

### Changed

- package.json: added `module` field for better tree-shaking support
- package.json exports: now provides both `import` (ESM) and `require` (CommonJS) mappings
- rollup config: dist/package.json now includes `module` and `exports` fields for consistency
- GitHub Actions workflows: updated Node.js versions from 12.x/14.x (EOL) to 18.x/20.x (LTS)
- GitHub Actions: updated all action versions from v1/v2 to v4
- GitHub Actions: added yarn cache to improve CI/CD performance

### Added

- npm-publish-beta workflow for pre-release tags (_-beta_, _-alpha_, _-rc_)

## [1.4.0] - 2025-11-12

### Added

- Collapser component and associated styles and stories
- react-collapsed dependency
- isFunction utility exported from utils

### Changed

- Storybook config updated to support .mjs files
- components index updated to export Collapser

## [1.3.0] - 2025-10-29

### Added

- Map/InfoWindow: support `markerOptions.infoWindowOptions.position { x, y }` to set pixelOffset

## [1.2.0] - 2025-10-16

### Changed

- Validations for valid values in Progress bar

## [1.1.0] - 2025-10-08

### Added

- markerData variable passed as argument to infoWindowContent function

## [1.0.0] - 2025-10-07

### Added

- Story data `MarkersWithInfoWindow` example in Map stories
- `infoWindowOpen` support in `Marker` via `markerData`
- `markerOptions.onInfoWindowChange` and InfoWindow mouse enter/leave handlers

### Changed

- Moved InfoWindow open/close logic from `Marker` to `Markers` with debounced hover behavior **BREAKING CHANGE** 🚨
- Updated `Map.stories.js` to include `WithInfoWindowTemplate` and control example

## [0.45.0] - 2025-09-30

### Added

- ProgressBar component with animated fill and accessibility attributes
- Storybook stories for ProgressBar

### Removed

- maxWidth in Chip component

## [0.44.0] - 2025-08-18

### Changed

- Round closeButton at Drawer

## [0.43.0] - 2025-07-28

### Added

- icon verified

## [0.42.0] - 2025-06-03

### Changed

- New logos of Janis Commerce

## [0.41.2] - 2025-05-23

### Fixed

- main key in rollback config

## [0.41.1] - 2025-05-23

### Changed

- Rollback export

### Removed

- axios library

## [0.41.0] - 2025-05-23

### Changed

- Updated build configuration and export setup
- Fixed dist folder configuration in rollup build
- Improved build command configuration

### Removed

- Removed axios dependency from package.json
- Removed preinstall script functionality

### Fixed

- Fixed export configuration in rollup build setup
- Fixed build process for better package distribution

## [0.40.1] - 2025-05-21

### Fixed

- stop animation fn on hover marker

## [0.40.0] - 2025-05-13

### Added

- startAnimation and stopAnimation functions
- zIndex prop

### CHANGED

- onDragEnd, onMouseOver and onMouseOut event functions

## [0.39.0] - 2025-05-13

### Added

- Enhanced map markers with animation support, including the ability to specify animation duration for each marker. Markers now animate automatically when added to the map.

## [0.38.0] - 2025-05-08

### ADDED

- forwardRef, useImperativeHandle and useEffect for set bounds and zoom in Map component

### REMOVED

- getCenterByGeolocationOrCenter, getGeolocationCoordinates map utils

## [0.37.0] - 2025-05-02

### Removed

- Prop iconSize to chip and format styles

## [0.36.0] - 2025-04-30

### Added

- Prop iconSize to chip and format styles

## [0.35.0] - 2025-04-24

### Added

- function to update marker in Map component

## [0.34.0] - 2025-04-15

### Added

- callback onDrag on Marker component

## [0.33.0] - 2025-04-10

### Added

- Memo for markers
- OnLoad cb on markers

## [0.32.0] - 2025-04-03

### Added

- markerOptions in map component

## [0.31.0] - 2025-03-14

### Added

- Full loader component
- Spinner loader component

## [0.30.0] - 2025-03-06

### Added

- Options prop to map

## [0.29.1] - 2025-02-26

### Fixed

- Center of map component

## [0.29.0] - 2025-02-21

### Removed

- Api direction from map Components

## [0.28.7] - 2025-02-18

### Changed

- Downgrade react version to 17

## [0.28.6] - 2025-02-18

### Fixed

- version of react-google-map/api to 2.7.0 to avoid error of jsx-runtime

### Changed

- Downgrade react version to 16

## [0.28.5] - 2025-02-13

### Removed

- script preinstall

## [0.28.4] - 2025-02-13

### Fixed

- script preinstall

## [0.28.3] - 2025-02-13

### Fixed

- deploy storybooks
- script preinstall

## [0.28.2] - 2025-02-13

### Fixed

- Script preinstall copy

## [0.28.1] - 2025-02-13

### Fixed

- Import map component
- Script preinstall

## [0.28.0] - 2025-02-12

### Added

- nvm file
- script to check installation command to avoid npm install
- Map component

## [0.27.1] - 2024-12-04

### Fixed

- Path export for icons.json

## [0.27.0] - 2024-12-04

### Added

- New icon
- Export all icons

## [0.26.0] - 2024-11-12

### Added

- New icon for filters

## [0.25.0] - 2024-10-14

### Changed

- rollup config to avoid errors with new version of react

## [0.24.0] - 2024-10-10

### Fixed

- export skeleton component

### Changed

- revert new docs to avoid publish error
- switch styles in components utils

## [0.23.0] - 2024-10-04

### Changed

- peer dependencies version of packages

## [0.22.0] - 2024-09-25

### Changed

- minor version of react and react dom in peer dependencies

## [0.21.0] - 2024-09-24

### Added

- export palette colors

### Changed

- viewPalette to palette name

## [0.20.0] - 2024-08-27

### Added

- Color darkblue and magenta

### Changed

- Styles of documentation

## [0.19.0] - 2024-07-10

### Added

- color lightTurquoise to palette

## [0.18.0] - 2024-05-31

### Added

- new color in palette

## [0.17.0] - 2024-05-27

### Added

- Component AvatarGroup

## [0.16.0] - 2024-04-26

### Added

- action to deploy storybooks
- Icon drag and drop

## [0.15.0] - 2024-04-22

### Added

- New colors in theme

## [0.14.0] - 2024-04-22

### Added

- New colors in theme

## [0.13.0] - 2024-03-09

### Removed

- util to get color in InitialAvatar

### Changed

- MainColor prop, now accept hex color

## [0.12.0] - 2024-03-08

### Added

- Component Avatar

## [0.11.0] - 2024-03-21

### Added

- Props component documentation

## [0.10.0] - 2024-03-12

### Added

- Added Drawer component

## [0.9.1] - 2024-02-29

### Fixed

- Fixed fontcolor of buttons

## [0.9.0] - 2024-02-19

### Changed

- Changed icon in storybooks
- Changed button theme
- Changed Unified themes
- Changed Button and Icon Test

### Removed

- Removed unused theme in favor to views actual theme

### Added

- Added controls in storybooks

## [0.8.0] - 2024-01-23

### Changed

- Changed Button to use Icon component

## [0.7.3] - 2022-12-04

### Fixed

- Fixed postpublish script permission

## [0.7.2] - 2022-12-04

### Fixed

- Fixed postpublish script

## [0.7.1] - 2022-12-04

### Fixed

- Fixed path postpublish script

## [0.7.0] - 2022-12-04

### Added

- Added slack notification

## [0.6.2] - 2022-12-04

### Fixed

- Fixed height of component Chip

## [0.6.1] - 2022-11-29

### Fixed

- Fixed validation chip when has icon and not children

## [0.6.0] - 2022-11-27

### Removed

- Removed repeated styles in Color component

## [0.5.0] - 2022-10-24

### Added

- Added peer dependencies to add styled components

### Removed

- Removed script post-install
- Removed hasText prop from Chip component

## [0.4.0] - 2022-03-14

### Removed

- Removed prop styles for chip component

## [0.3.0] - 2022-09-29

### Changed

- Remove validation for internal link

## [0.2.1] - 2022-09-29

### Fixed

- add export for Link component

## [0.2.0] - 2022-09-29

### Changed

- revert button removing link props
- revert Link removing react router link

## [0.1.0] - 2022-09-16

### Added

- Add link prop in chip component

## [0.0.15] - 2022-07-26

### Added

- Add Input and Textarea components
- Add Image component
- Add QRCode component
- Add ColorPicker component
- Add HTML component
- Add tests for global utils

### Changed

- Changes in Chip component properties

### Fixed

- Fix textarea error height

## [0.0.14] - 2022-06-11

- Fix publish package to npm bugs. From 0.0.3 to 0.0.14

## [0.0.2] - 2022-06-11

### Fixed

- Fix github action error with storybook

## [0.0.1] - 2022-06-11

### Added

- Add Checkbox component
- Add Switch component
- Add Button component
- Add Icon component
- Add Color component
- Add Chip component
- Add base config for make, test and document a react components
- Add base config rollup
