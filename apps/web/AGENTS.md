# Web App Guide

This document explains how the `@bus/web` workspace is organized, how data flows through the frontend app, and which conventions to follow when adding or changing web features.

Paths in this document are relative to `apps/web/`. For example, `app/pages/` means `apps/web/app/pages/` from the repository root.

Use this as the default guide for new work. When a change touches multiple areas, prefer keeping the structure and naming consistent with the patterns described here instead of introducing a new local style.

Keep `apps/web/README.md` focused on frontend product overview, setup, and usage. Small implementation conventions and team-facing coding notes should live in this file instead of being added to the README.

When updating `README.md`, prioritize:

- open data sources
- user-facing features
- high-level architecture
- local development and deployment setup

Avoid implementation-level field mappings, low-level data reshaping details, or internal helper behavior in the README unless those details are necessary for someone to run or understand the project at a high level.

## 1. Project Overview

This is a React + React Router bus application with Redux Toolkit for app state and RTK Query for bus API requests.

The current product structure is page-driven:

- `Favorite`: saved stops and quick access
- `Routes`: search-based route discovery
- `Nearby`: nearby station discovery based on geolocation
- `Route`: route detail view
- `Settings`: app preferences such as language selection

At a high level, most features follow this flow:

1. A page under `app/pages/` owns the screen-level flow.
2. Reusable UI is extracted into `app/components/`.
3. Shared data fetching lives in `app/modules/apis/`.
4. Global or cross-page state lives in `app/modules/slices/`.
5. Shared domain models live in `app/modules/interfaces/`, `app/modules/types/`, `app/modules/enums/`, and `app/modules/consts/`.

## 2. Directory Guide

### `app/pages/`

Pages are route-level entry points. They should own:

- screen composition
- route params and page state
- coordination between data, UI sections, and navigation

They should not become dumping grounds for every detail renderer. When a page starts carrying a self-contained subsection with its own presentation logic, extract that subsection into `app/components/`.

Current examples:

- `AppLayout.tsx`: shared page shell
- `Favorite.tsx`: default index page
- `Routes.tsx`: route search flow
- `Nearby.tsx`: geolocation and nearby station flow
- `Route.tsx`: route detail page
- `Settings.tsx`: app settings flow

### `app/components/`

Components are reusable UI building blocks. They may be:

- cross-page components such as inputs, links, or modals
- page-adjacent components grouped by feature, such as `app/components/nearby/`

Use feature folders when a set of components clearly belongs to one page or one domain area.

Examples:

- `app/components/nearby/NearbyStationDetail.tsx`
- `app/components/nearby/NearbyStationMap.tsx`
- `app/components/nearby/NearbyStopRoutes.tsx`

Component extraction is usually a good idea when:

- a JSX block is long enough to hide the page flow
- a UI block has its own inputs and rendering rules
- a section should feel like a named concept in the domain

### `app/modules/apis/`

This folder owns remote data access and response transformation.

Responsibilities:

- define RTK Query endpoints
- transform raw API responses into app-facing models
- centralize API error handling behavior

Keep API response adaptation here rather than spreading raw field mapping across pages.

### `app/modules/slices/`

Redux slices belong here. Use slices for cross-page or app-level state, not for purely local component state.

Current examples include:

- geolocation state
- favorite stops
- city geo data
- global modal state

If a state value only affects one component or one page and does not need store-level access, prefer `useState` or a local hook instead of adding a slice.

### `app/modules/interfaces/`

Put reusable object-shaped domain models and API contracts here.

Good fits:

- API response object shapes
- transformed app-facing object models
- feature-specific reusable objects such as `NearbyStation` or `StationRoute`

Prefer explicit field types in public interfaces. Avoid indexed access types such as `Stop['StopName']` unless you are doing real type plumbing and there is a clear payoff.

Strongly related raw and transformed models may live in the same file when they are maintained as a pair, such as `TdxStop` and `Stop`.

Split raw and transformed models into separate files only when:

- the file becomes too large
- the raw and transformed models diverge significantly
- the transformed model is reused independently enough to justify separation

### `app/modules/types/`

Put reusable type aliases, tuples, utility types, and shared non-object type helpers here.

Good fits:

- coordinate tuples
- localized text helper types
- shared unions or mapped utility types

If something is primarily an object model with named fields, it probably belongs in `interfaces/` instead.

When a file only needs another module for type extraction, prefer type-only references that do not pull the module into the runtime graph unnecessarily.

Prefer patterns such as:

- `type LocaleShape = typeof import('../i18n/locales/zh-TW').zhTW`

Avoid patterns such as:

- value imports used only for type extraction
- `import type { zhTW } ...` combined with `typeof zhTW`

This keeps type references explicit, avoids unnecessary runtime imports, and makes translation-key typing easier to maintain.

### `app/modules/enums/`

Use enums for stable, domain-level categorical values such as city, direction, or status types.

If enum values need user-facing labels or derived metadata, define a colocated map such as `directionMapName` and derive from the enum plus that map. Do not scatter hard-coded label strings across the app.

### `app/modules/consts/`

Use this folder for shared static lookup data and constant maps.

Current examples:

- city names
- area names
- direction labels
- geolocation messages

Use `consts/` for plain constant data. If the value represents behavior or transformation logic, it likely belongs in `utils/` or a component/module instead.

### `app/modules/utils/`

Use utilities for shared pure logic that is not tied to rendering.

Good fits:

- geographic lookup helpers
- enum helpers
- sorting or formatting helpers used in multiple places

When iterating over enum members in app code or tests, prefer shared helpers such as `getEnumValues(...)` instead of repeating raw `Object.values(...)` enum traversal inline.

Do not move tiny single-file implementation details into `utils/` too early. If logic is only used in one page or one component and is still easy to read there, keep it local.

### `app/modules/hooks/`

Place reusable custom hooks here when they encapsulate behavior shared across pages or components.

Examples:

- geolocation watching
- favorite stop behavior

If a hook is truly private to one component and unlikely to be reused, keeping it next to that component is acceptable.

## 3. Routing And State Architecture

### Routing

Routes are declared in `app/routes.ts`.

Current route structure:

- `/` -> `AppLayout`
- index -> `Favorite`
- `/routes` -> `Routes`
- `/routes/:city/:id` -> `Route`
- `/nearby` -> `Nearby`
- `/settings` -> `Settings`

When adding a new page, define the route in `app/routes.ts` and place the page component under `app/pages/`.

This project should follow React Router v7 framework mode conventions wherever practical.

Prefer React Router's built-in primitives for route state and navigation behavior, such as route modules, route params, search params, links, navigation helpers, and framework-mode file conventions, before introducing custom wrappers or ad hoc URL state helpers.

This project is deployed with GitHub Pages and React Router v7, so all `href`, asset URLs, icon links, and similar path-based settings must account for the difference between the local base URL and the production GitHub Pages base URL.

When adding or changing URL-like values, use relative paths by default so they work in both local development and the deployed GitHub Pages base path. Do not assume the app is always served from `/`, and do not hard-code root-absolute paths unless there is a clear, documented reason.

### Store

The Redux store lives under `app/modules/store/`, with `index.ts` as the store entry and colocated setup helpers such as preload logic beside it.

Use the store for:

- app-wide UI state
- cross-page domain state
- data that needs central coordination

Do not push local rendering state into Redux unless there is a strong reason.

Locale selection is a valid Redux use case in this project because it is app-wide state that affects navigation, page copy, and document-level metadata.

This project should also follow Redux Toolkit and RTK Query conventions wherever practical.

Prefer standard Redux Toolkit patterns such as slices, typed selectors, typed dispatch, RTK Query endpoints, and API-layer transforms before introducing custom state containers or alternative async data flow patterns.

### API Data Flow

The preferred data flow is:

1. Fetch raw data via RTK Query in a source API: `app/modules/apis/bus.ts` for TDX through the proxy, or `app/modules/apis/database.ts` for the app's own API
2. Transform raw fields into app-facing shapes inside the API layer
3. Consume transformed models in pages and components

This keeps pages focused on behavior and presentation instead of raw response cleanup.

While base data is moving from TDX to the app API, some data can come from either source. For that data, `app/modules/apis/transit.ts` owns the choice:

- `transitApi` endpoints decide which source to call, combine source requests when needed, and return the same app-facing model in both modes
- pages and hooks call `transitApi` hooks and must not check `isDatabaseApiEnabled()` or call both sources themselves
- `transitApi` calls source endpoints with `initiate(..., { subscribe: false })`, so source caches stay short-lived and are shared between transit endpoints
- keep cached transit models locale-independent; store `LocalizedText` and pick the display string in the hook or component
- when one source returns related data together and the other needs extra requests, express that in the model, such as nullable `routesByStationId`, rather than branching on the source in the hook

Data that only exists in one source can stay on that source's API until it has a second source.

Route realtime data goes through `transitApi.getRouteRealtime`, which returns the API's `ApiRouteRealtime` model in both modes. In local API mode it reads `GET /api/realtime/routes/:uuid`. In TDX mode it calls the three TDX realtime feeds through `busApi` and runs `calculateRouteRealtime` from `@bus/shared`, the same code the API runs. Change realtime matching rules in that shared code, not in web hooks or components, so both modes stay in step. Realtime source requests use `forceRefetch: true`, since polling must reach the source each time.

When the same kind of API request must be sent to multiple sibling targets, such as multiple cities in the same area, prefer `await Promise.all(...)` over sequential requests unless request ordering or rate limiting is a real requirement.

If both city-level and area-level RTK Query endpoints exist, only export the hooks that are actually used by the app. Do not keep unused lower-level hook exports around by default.

Across the project, prefer `async` / `await` over chained `.then()` / `.catch()` promise style unless there is a clear reason not to.

When shaping API requests, prefer narrowing the response as close to the server as practical instead of over-fetching and filtering everything in the client.

Prefer query patterns such as:

- `$select` to request only the fields the current screen actually needs
- `$filter` by stable identifiers such as `RouteUID`, `StopUID`, `StationID`, or similar keys when the page only needs a subset
- coordinate or bounding-box filters for nearby/location-driven screens when the API supports them

For performance-sensitive pages, avoid loading full city-wide or area-wide datasets if the user is only looking at one route, one station, or one nearby geographic slice.

When TDX route-like models contain time fields that should be exposed as `Date` objects in the app, perform that conversion in page-level or feature-level hooks after the RTK Query cache layer, not inside `transformResponse`.

This project should keep RTK Query cache data serializable. Avoid placing `Date` instances directly into RTK Query cached responses, since that can trigger Redux serializability warnings and make cache behavior harder to reason about.

In practice, this means:

- keep API-layer route time fields as strings in RTK Query data
- convert them to `Date | null` in page or feature hooks right before component consumption
- prefer a shared helper at the page / hook layer when multiple screens need the same conversion

When handling API or query errors, prefer interpreting the error by its actual type, status, or accompanying data state instead of collapsing it to a bare boolean too early. For example, distinguish between:

- a real transport or proxy failure
- a successful response with empty data
- a partial-data scenario where one source succeeded and another failed

Avoid `Boolean(error)` style checks when the UI behavior depends on the difference between those states.

Route realtime vehicle ETA matching lives in `calculateRouteRealtime` in `packages/shared`. It uses `RealTimeNearStop.A2EventType` as the primary signal for whether the bus is arriving at the current stop or has already departed it.

- when `A2EventType` indicates arriving, prefer the current stop ETA
- when `A2EventType` indicates departed, prefer the next downstream ETA
- only fall back to neutral realtime messaging such as `In service` when the matched ETA data does not provide a usable countdown

Do not regress the route page back to showing `Not departed yet` for a vehicle that the realtime feed already places on the road, and do not let a stale current-stop ETA override the `A2EventType`-based current-vs-next-stop choice.

For the `Route` page specifically, keep the stop list as a stop-based ETA view whose ETA labels come from each stop's realtime arrival, which the shared calculation derives from `EstimatedTimeOfArrival`. If realtime vehicle information is shown in the list, limit it to location-style cues such as vehicle plate badges placed beside the stop row, and do not let those badges replace, derive, or redefine the stop's ETA text. `EstimatedTimeOfArrival` answers "when does this stop get service", `RealTimeNearStop` answers "which stop is a vehicle near right now", and `RealTimeByFrequency` answers "where is the vehicle GPS position right now", so keep those data flows separate in both code and UI.

For stop-focused location UX, keep page roles distinct:

- on the `Nearby` page, distance-from-user is valid primary context and may be shown in stop detail views
- on the `Route` page, do not add distance-from-user to the stop list by default; keep that page focused on route structure, ETA, realtime vehicle cues, and stop actions
- external stop navigation should open Google Maps with the stop as the destination; do not rely on browser geolocation as an explicit origin in the outbound URL unless the product direction changes again

For map popups on both `Route` and `Nearby`, keep stop popups lightweight:

- stop popups should only identify the selected stop: the stop name on a single line, plus the bearing label on `Nearby`
- on small screens, the `Route` stop popup may add the navigation button and the stop's ETA, so a collapsed bottom sheet does not hide them
- richer detail such as distance, address, route badges, or navigation actions should live in the sidebar on desktop or the bottom sheet on small screens unless there is a strong product reason to duplicate them in the popup
- tapping the selected stop or vehicle marker again clears the selection and closes its popup

For map page layout, `MapSidebarLayout` shows the page panel in a sidebar on desktop and in `MapBottomSheet` on small screens. The sheet snaps to a peek bar, half height, and full height and cannot be dismissed. Pages open it at half height, collapse it to the peek bar after a list selection that should show the map, and raise it when a map selection needs the list. Do not add separate map buttons for opening the list. The sheet's content always ends at its visible bottom edge, so a list scrolls only within what is on screen and scrolling a selected item into view works at every height. Keep page headers inside the panel's scroll area, with tabs sticky at the top, so the list keeps room at half height.

For shared map behavior, keep `BaseMap` responsible for common map-level concerns such as:

- rendering the user-location marker
- showing the built-in focus-my-location control when `showUserLocation` is enabled
- padding the map by the overlay insets from `MapOverlayInsetsContext`, so the mobile header and bottom sheet never cover centered or fitted content

Do not re-implement those common controls separately in page components when the behavior belongs to the base map layer.

For the `Routes` page specifically, keep keyword search ranking deterministic and user-comprehensible:

- prioritize exact route-name matches first
- then route-name prefix matches
- then route-name contains matches
- then departure / destination contains matches
- only use recently viewed routes as a fallback inside the same keyword-match tier, using recent-view order as the tie-breaker
- when the keyword is empty, do not show the normal route search result list; show recently viewed routes if available, otherwise show the search-start prompt

Because the deployed TDX proxy key is shared by all visitors, design request timing with the TDX per-key second-level limit in mind. Avoid route-detail request bursts that stack multiple realtime calls into the same second as large base-data requests when a small delay or staged startup would preserve the user experience.

For route realtime specifically:

- prefer delaying initial realtime requests slightly after the base route data has loaded instead of firing every route-detail request at once on first paint
- when realtime data comes back rate limited, prefer a short automatic backoff before retrying instead of immediately hammering the upstream again
- for `RealTimeByFrequency`, prefer keeping the request narrowed by stable route identifiers, but avoid `$select` combinations that upstream rejects with `400`; reliability is more important than aggressively trimming that response
- use user-facing copy that clearly distinguishes "too many people are querying right now" from generic upstream outages or empty realtime data
- reflect shared rate-limit caveats in `README.md` so deployers understand that concurrent usage can temporarily make realtime queries unavailable

For local development, use the bundled Cloudflare Worker proxy with `VITE_PROXY_API_BASE_URL`. The default development flow should work through `pnpm run dev`, which starts both the app and the local Worker proxy.

Treat both the TDX `client_secret` and the resulting bearer token as sensitive credentials. A GitHub Pages frontend must not be the long-term place where those credentials are exposed.

The preferred deployment direction is:

1. Keep the frontend as a static app.
2. Move TDX authentication and request proxying behind a thin server-side layer.
3. Prefer Cloudflare Workers as the first option for that proxy, unless another platform is already in active use.

Do not reintroduce a frontend `VITE_TDX_TOKEN` flow as a normal path. Both local development and public deployment should route TDX requests through the proxy unless there is a temporary, explicitly documented exception.

For TDX rate-limit planning, use the current `Route` page behavior as a rough baseline:

- the page issues 3 real-time requests per polling cycle: `EstimatedTimeOfArrival`, `RealTimeNearStop`, and `RealTimeByFrequency`
- the current polling interval is 30 seconds
- when the page is visible, that is roughly 6 requests per minute for one open `Route` page
- extra traffic can still happen on reconnect, route changes, hard refresh, or multiple open tabs

This means the bronze-tier limit of `5 requests/second/key` can still be too tight for sustained route-detail real-time usage once hard refreshes, reconnects, and multiple concurrent users are factored in. In practice, request pacing and backoff are still necessary even on the paid per-second tier.

## 4. UI And Copy Rules

### Language

Use English for developer-facing console output such as:

- `console.warn`
- `console.error`
- logs

Use Traditional Chinese as the default source language for user-facing UI copy such as:

- alerts
- empty states
- inline warnings
- buttons, labels, and helper text shown to users

For translatable UI copy, do not hard-code those strings directly in pages or shared components. Prefer `react-i18next` translation keys and keep the source strings in `app/modules/i18n/locales/`.

For shared i18n helpers that map domain values to translated labels, prefer returning translation keys from `utils/` and call `t(...)` at the component or hook layer instead of passing `t` into the utility. Keep `utils/` pure where practical, and make the i18n dependency visible at the render boundary.

Current app locale rules:

- supported locales are currently limited to `zh-TW` and `en`
- default locale is `zh-TW`
- locale state lives in Redux
- locale persistence lives in `localStorage`
- `AppI18nProvider` is responsible for syncing the active locale to both `i18n` and `document.documentElement.lang`
- when adding new translatable static copy, prefer extending the existing locale resource shape instead of creating one-off local translation objects

For TDX-backed localized text such as route names, stop names, departure labels, or destination labels, do not assume `['zh-TW']` is always the rendered field going forward. Follow the current i18n rollout plan and keep locale-aware access explicit and readable as those screens migrate.

TDX English route and subroute names may be less specific than the Traditional Chinese source data. When multiple nearby routes appear to share the same English name, do not assume they are the same service from display text alone; use the Traditional Chinese name to double-check whether they are actually different variants.

### UI Structure

Prefer components that express domain concepts clearly.

For example, if a JSX block represents "routes under a nearby stop", naming and extracting it as `NearbyStopRoutes` is better than leaving a long anonymous block inside a page.

When reviewing a UI block, ask:

- Is this a screen-level concern that belongs in the page?
- Or is this already a named piece of the feature that deserves its own component?

When working with Mantine components, prefer Mantine props, variants, spacing, radius, color, and layout primitives over custom `style` or `styles` overrides whenever the built-in API can express the same intent. In practice:

- use style props such as `flex`, `miw`, `mih`, `w`, `h`, `bg`, `c`, `fw`, `fz`, `lh`, `lts`, `td`, `bd`, `bdrs`, and `display` instead of the matching CSS properties
- use `Paper` with `shadow` for surfaces that need a shadow, and components such as `Center` and `UnstyledButton` instead of hand-written flex centering or button resets
- use Mantine CSS variables, such as `var(--mantine-color-white)` or `var(--mantine-radius-xl)`, or `alpha()` with a theme color, when a value has to go through `style`
- keep `style` only for what props cannot express, such as `z-index`, `overflow`, `cursor`, `pointer-events`, custom CSS variables, or per-corner radii

Cards take their look from the `Card` defaults in `ThemeProvider`: the large radius, a light gray fill that matches the nearby stop list items, an extra-small shadow, and no border. Do not override these per card.

Avoid ad hoc odd pixel values such as `11px` or `13px` unless there is a clear reason grounded in an existing design pattern or third-party constraint. Prefer consistent Mantine sizing, spacing tokens, or even-numbered pixel values when custom sizing is still needed.

`ThemeProvider` overrides Mantine's built-in `blue`, `orange`, `teal`, `yellow`, `red`, `pink`, and `gray` with validated palettes, so use those color names in components. Map code that needs raw values, such as route line paint and the DOM map markers, reads them from `MAP_COLORS` in `app/modules/consts/mapColors.ts`, including the white marker outline. Keep the color roles described in `docs/plan.md`: blue for the route and primary actions, orange for vehicles and realtime cues, teal for the highlighted stop, and red and yellow only for status messages.

For badge-based route UI, keep badge semantics consistent across the app:

- route name plus direction: `Badge` with `color="blue"` and `variant="light"`
- city: `Badge` with `color="gray"` and `variant="light"`

For responsive logic, prefer breakpoint-based names such as `isSm` or `isMd` over device labels such as `isMobile` or `isTablet`, and derive media queries from Mantine theme breakpoints when practical.

### Rendering Patterns

Use simple inline template rendering for very small, one-off sections.

Avoid building a conditional `ReactNode` in a local variable and then dropping that variable into the returned JSX when the block has real structure or domain meaning. If a conditional branch is substantial enough to deserve a name, prefer extracting it into a small named component and choose between components in the template instead.

Use data-driven `map` rendering when:

- the UI is clearly a repeated structure
- multiple rows or sections share the same shape
- the mapping improves readability instead of hiding it

Do not force array-driven rendering when the data only contains one or two fields and the JSX becomes harder to understand.

When a section is still rendering loading skeletons for its primary content, suppress empty-state, no-data, or warning messaging for that same section until the loading state has resolved. Do not show skeletons and "nothing to show" style messaging at the same time for the same content block.

## 5. Model And File Placement Rules

When deciding where a new shape or helper should live, use this quick guide:

- Reusable object model: `app/modules/interfaces/`
- Reusable alias/tuple/union/helper type: `app/modules/types/`
- Enum category: `app/modules/enums/`
- Enum display map or static lookup data: `app/modules/consts/`
- Shared pure helper logic: `app/modules/utils/`
- Cross-page or shared behavior hook: `app/modules/hooks/`
- Feature UI block: `app/components/<feature>/`
- Screen entry point: `app/pages/`

Keep types inside a component file only when they are truly private to that component alone.

## 6. Testing Guidance

Prefer colocated tests for small modules and utilities using `*.test.ts` next to the implementation file.

Use `*.test.ts` and `*.test.tsx` consistently across the repository. Do not mix `*.spec.*` and `*.test.*` naming styles.

Only move tests into a dedicated folder such as `__tests__/` when:

- the directory becomes crowded
- shared fixtures or helpers make it worthwhile

Testing priorities:

- app logic
- user-visible behavior
- component contracts

For utility functions, prefer focused unit tests.

When a test needs expected values that already exist as exported constants, fixtures, or config objects, import and reuse them instead of retyping the same strings inline.

For React components, prefer testing:

- state branches
- user interactions
- parent-child contracts

Avoid brittle assertions against:

- third-party DOM structure
- generated class names
- animation details
- map library internals

When UI copy is primarily presentational, prefer matching the important user-facing meaning instead of locking tests to exact punctuation or badge text composition. Use exact text assertions for messages, labels, or copy that are part of the real product contract, and use looser matchers for formatting-oriented display strings.

For integrations with heavy UI libraries or maps, prefer lightweight mocks that preserve the component contract instead of testing the third-party library itself.

### Test Maintenance Notes

When updating or adding tests in this repository, prefer these conventions:

- import shared message constants or exported copy objects when the UI text already exists in app code, instead of hard-coding the same user-facing strings again in tests
- prefer stable selectors such as `getByRole`, `getByLabelText`, or named `getByText` queries over positional selectors like `getAllByRole(...)[0]`
- use `data-testid` only when accessible queries or stable text queries would be unclear or fragile
- for timer-based hooks, use fake timers with `act(...)` and focus assertions on delay, reset, and cleanup behavior
- keep UI tests centered on user-visible behavior, state branches, and component contracts rather than third-party DOM internals

Current shared testing mechanisms:

- use `app/test/setup.ts` for shared jsdom test setup such as `jest-dom`, automatic `cleanup()`, and browser API shims required by Mantine or scroll-sync behavior
- use `app/test/render.tsx` for shared provider wrappers such as `renderWithStore`, `renderWithProvidersAndRouter`, and `renderRoute`
- prefer these shared render helpers when the test is only repeating provider boilerplate; do not recreate the same Mantine, Redux, or router wrapper inline across multiple test files
- keep shared render helpers infrastructure-focused; they should provide providers and route context, not hide scenario-specific state, mock data, or user actions
- local test-file helpers are encouraged when they are thin and repetitive, such as a small route-page render helper or grouped mock reset/default-return setup
- do not introduce large scenario helpers that hide the important test preconditions; mock state and branch-specific query responses should remain visible in the test file

Layout behavior that jsdom cannot measure, such as the mobile bottom sheet height, list scroll sync, and horizontal overflow, belongs in the Playwright tests under `e2e/`. Run them against the synthetic TDX data in `e2e/fixtures/transit.ts` through `mockNetwork`, and wait for the route realtime message before measuring the list, since it shifts the content when it appears.

Current testing cleanup backlog:

- continue consolidating obviously repeated provider boilerplate or mock reset code when the helper remains small, honest, and easy to inspect

## 7. Commit Rules

Follow Conventional Commits for commit messages.

Format commit subjects as:

`<type>[optional scope]: <description>`

Use:

- `feat` for new user-facing functionality
- `fix` for bug fixes and behavior corrections
- other types such as `docs`, `refactor`, `test`, `chore`, `build`, `ci`, `style`, and `perf` when appropriate

Use an optional scope when it adds useful context, such as:

- `fix(nearby): ...`
- `refactor(geolocation): ...`

Keep the subject concise and imperative.

Commit body rules depend on how the commit is created:

- if the user creates a commit manually, a body is optional
- if an AI agent creates the commit, always include a body

Commit body rules:

- add a blank line between the subject and body
- explicitly summarize the concrete changes included in the commit
- do not leave the body vague or generic
- do not write literal `\n` sequences in the commit message; use real line breaks in the body

Mark breaking changes with `!` in the header or a `BREAKING CHANGE:` footer when needed.

This repository uses Husky hooks as a local quality gate:

- `pre-commit` runs `pnpm run lint` and `pnpm run typecheck`
- `commit-msg` requires a Conventional Commit header unless Git has an
  active merge (`MERGE_HEAD`) and the header starts with `Merge ` followed
  by a description
- `pre-push` runs `pnpm run test`

When preparing changes, expect these hooks to run unless the user explicitly asks to bypass them.

## 8. Working Style Expectations

When making changes in this repository:

- preserve existing structure unless there is a clear architectural reason to improve it
- prefer small, named components over long anonymous JSX blocks
- keep data transformation close to the API layer
- keep page files focused on screen flow
- choose readability over clever abstraction
- if a useful cleanup or follow-up is small enough to complete safely in the current task, prefer doing it directly instead of recording it as future todo work

Prefer naming that matches the actual runtime behavior. For client-side cache bootstrap flows such as reading IndexedDB or localStorage and populating app state on startup, avoid `hydrate` / `hydration` wording by default, since that can be confused with SSR or store rehydration. Prefer names such as `load...FromCache`, `restore...FromCache`, or `initialize...FromCache` unless the code is truly about SSR hydration or a formal rehydration mechanism.

For client-side persistence key values, prefer the string format `bus-{scope}-{content}` so localStorage keys, IndexedDB keys, and similar client-side records stay recognizable and project-scoped.

For client-side persistence constant names, match the runtime role of the data:

- use `...CACHE_KEY` for cached data such as reusable API or asset snapshots
- use `...STORAGE_KEY` for persisted user data or preferences that are not being treated as cache

If a new pattern is introduced, it should make the surrounding code easier for the next person to navigate, not just shorter.

Use file length as a readability signal. When a file approaches or exceeds roughly `300` lines, pause and evaluate whether a clearly named component, hook, or utility should be extracted.

This is a soft guideline, not a hard cap. A file may stay above that size when its responsibility is still cohesive and the flow remains easy to follow.

When a page starts accumulating query calls, derived data shaping, loading-state coordination, and message selection in the same file, prefer extracting a feature-specific data hook so the page can stay focused on screen composition and interaction flow.
