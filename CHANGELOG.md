# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [2.2.0] — 2026-12-13

### Added

- Choose Arabic in Settings → General. Thanks to @A-AL-ANAZI for the translation (#318). The dashboard layout remains left to right.

### Fixed

- Updated the WebSocket library to fix a memory exhaustion vulnerability (#317).

## [2.1.0] — 2026-11-10

### Added

- **Scenes on light cards.** A large light card can show up to three Home Assistant scenes as chips. Pick them in Edit card.
- **Livelier small sensor cards.** Gauges and rings draw in with a tint, ticks and a marker that ripples when the value changes. Bars get segment ticks, and a new Trend style shows a small 24-hour graph beside the value.
- Temperatures, prices, sensor values and light brightness glide to new values. With reduced motion on, they change at once.
- Vacuum, car and cover cards use their empty space. The vacuum shows its last run and progress, the car its charging time, and covers get Closed, Half and Open chips.
- An optional "what happens next" line shows the cheapest power hours, coming rain or snow, and when the vacuum finishes. Turn it on under Appearance → Card style.

### Changed

- Small light cards show the brightness beside the slider.
- Gauges, rings and bars share one stroke width and number position.
- Long names follow one rule on every card: they wrap between words, shrink a step if a word is too long, and only then end in "…".
- In edit mode the move, edit and remove buttons sit together in one pill in the top corner, so they no longer cover values.
- Phones narrower than 420 px use two columns. Cards with their own buttons and bar or trend sensors take a whole row, and a card left alone widens instead of leaving a gap.
- A wide card fills the space beside a tall card.
- A single light opens a narrow popup, and System settings dim and blur the page behind them.

### Fixed

- Calendar and to-do cards show only whole rows, with "+N more" for the rest.
- Calendar, to-do and sensor cards no longer sometimes stay empty.
- Moment titles are no longer clipped, and the camera image fills the frame.
- The "No music" ring stays inside short media cards, and light themes tint the card with the album colour.
- The small weather card no longer draws text over its graph.
- The alarm card no longer repeats its name, and mower buttons sit side by side.

## [2.0.0] — 2026-11-09

### Added

- **Appearance studio.** Themes, fonts, card style and background now live in one panel with visual tiles, and the dashboard shrinks beside it so you see each change as you make it. On narrow screens, hold to peek at the dashboard.
- **Aluminium**, a new theme, replaces Flat. A saved Flat theme moves to Dark with the flat card material.
- **Full-screen moments.** Media cards can take over the tablet while something plays. Camera cards and other cards can do the same when a rule matches, such as the doorbell ringing or the washing machine finishing. Turn it on at the end of Edit card.
- Every card can change entity from a searchable list, and rules that point at the old entity follow along.
- Removing a card can be undone. Cards scroll the page when dragged to the edge, and pages can be reordered by touch.
- A **General** tab in System gathers language, units, lock and behaviour.
- The server backs up its database every day and keeps seven copies.
- Sync can load the layout from another device, and conflicts or a paused sync are shown without opening the panel.

### Changed

- Cards being edited no longer operate the house. Only the drag handle, pencil and trash button respond.
- Edit card puts what a card needs to work first. Visibility, moments and Popup trigger come last.
- The Back button closes the top popup instead of leaving the dashboard.
- The Android TV popup now matches Apple TV, and standby counts as off.
- Sync checks every 30 seconds while the page is visible, so a change can take up to half a minute to reach another device.
- Popups open without page jumps or flashes, and the background glow no longer shows rings on tablets.
- On phones the title and clock share one row. Battery, lights and rooms share one header.
- Docker Compose points at Home Assistant on the host by default.
- The add-on stops briefly during Home Assistant backups, so its database is always copied safely.

### Fixed

- Sensor and weather graphs read Home Assistant's real history and keep refreshing while on screen.
- Unavailable devices get no commands from any card or popup, and say Unavailable instead of Off or 0.
- Cards dim and lock when Home Assistant cannot be reached, and the connection is now checked on wall tablets too.
- Controls that only appeared with a mouse now show on touch screens, and small controls have 44 px touch areas.
- Alarm keeps Disarm during the countdown, and actions without a code run at once.
- Open on locks, unlocking from room and car popups, and starting a car engine now need a confirming tap.
- Climate + and − add up quick taps and respect the thermostat's limits. Sliders send when you stop moving them.
- Nordpool shows negative prices and applies support hour by hour. The cost popup no longer flashes or draws a red bar at midnight.
- Calendar popups follow their card, keep events after a failed update and list multi-day events on every day.
- The vacuum, room, lights, battery and media pages and popups got a long list of fixes, including room lights that could not be switched.
- Duplicated cards no longer vanish, popup triggers save the rule you see, and number fields no longer rewrite themselves while you type.
- Cards and popups work with a keyboard and name their controls for screen readers.

## [1.26.0] — 2026-11-07

### Added

- Every popup now shares one design: the same header with icon, title and status, a close button that stays in view, one scrolling area, and segmented controls for choices. Text is no longer italic, and missing translations are filled in for all eight languages (#293–#296).
- Locks get their own popup with Lock and a confirmed Unlock, a code field and a readable history (#294).
- Add card can add cards of several types in one go and remembers what you picked for each type (#295).
- Tunet's own dialogs replace the browser's confirm prompts, for example when deleting a page or overwriting a profile (#295).
- Light cards can follow the colour of the light (**Use light color** in the card settings), and the light popup now shows the light's true colour, saturation and white temperature (#292).

### Changed

- Popups fade out when closed. Escape closes only the top popup, a drag that ends on the backdrop no longer closes it, and text fields no longer open the on-screen keyboard on touch devices (#293).
- Times read as "today 14:31" or "yesterday 23:02" instead of "34h 1m ago" (#293).
- The dashboard cards are now written in TypeScript (#297–#302).
- Dependency updates, including home-assistant-js-websocket 9.8.1 and lucide-react 1.66 (#284).

## [1.25.4] — 2026-11-04

### Fixed

- Climate cards and controls show the selected mode when an integration does not report its current action, instead of incorrectly showing Idle (#289).
- Camera feeds keep their loaded state and working fallback during background refreshes. Snapshot refresh parameters are now included before Home Assistant signs the URL, preventing authentication failures (#290).

## [1.25.3] — 2026-11-03

### Fixed

- A browser that already had the dashboard open no longer keeps showing the previous version after an upgrade. The cached fallback page is now replaced on every release instead of staying until the site data is cleared (#286).

## [1.25.2] — 2026-11-01

### Before updating the Home Assistant add-on

**Upgrading from 1.25.1 or earlier? Turn off automatic updates until you have exported
the profiles you want to keep.** Export your current dashboard first, then load and
export each saved profile under **System → Profiles → Export to file**. After updating,
import each file and save it as a profile again. Repeat for each Home Assistant user.

The old container-local database is not migrated or included in a normal Home Assistant
backup. Exports preserve individual layouts, not complete settings history. Your active
dashboard remains in the same browser if its site data is retained. See the
[upgrade steps](https://github.com/oyvhov/Tunet/blob/v1.25.2/hassio-addon/README.md#before-the-first-storage-update).

### Fixed

- Profiles and settings now use persistent add-on storage, so later updates preserve them (#267).
- An expired Ingress session no longer clears the Home Assistant token (#268).
- The Ingress panel can reuse the surrounding Home Assistant login (#269).

## [1.25.1] — 2026-11-01

### Fixed

- Person maps use OpenStreetMap tiles without an API key, removing the CARTO watermark while keeping light and dark map views (#280).

## [1.25.0] — 2026-10-25

### Added

- Sensor card actions can ask for confirmation: the first tap arms the action for three seconds and a second tap runs it. This works for the button, icon and whole-card triggers and for the on/off toggle, and the confirmation text can be changed (#255).
- A centered layout for large sensor cards that show a state. It looks like the inactive media card, with a round green or red action button (#255).
- Music Assistant players get a Music Assistant button in the media popup and on the media page. It opens the Music Assistant add-on panel in Home Assistant, or an address set under Settings → Connection (#256).
- A new "Open link" sensor card action opens a web address in a new tab, for example as a shortcut to Music Assistant (#256).

## [1.24.2] — 2026-10-25

### Fixed

- The Home Assistant add-on builds again: the base image's pinned musl conflicted with the newer musl-dev pulled in by g++ (#253).
- Lawn mower popup triggers open the mower details again; the mower id was never set, so the popup stayed empty (#251).

### Changed

- Continued the TypeScript migration: config, translations, icons, utilities, services, shared types, contexts and hooks are now strict TypeScript (#246, #247, #248, #249, #250).

## [1.24.1] — 2026-10-24

### Fixed

- Settings changed from the settings panels (theme, language, page tabs, grid, header) now sync to the server; before, only changes made in edit mode were uploaded (#244).
- An edit finished while another upload was running, or an upload that failed, is retried instead of staying only on the device (#244).
- Turning off auto-sync also cancels an upload that was already waiting (#244).

### Changed

- Server code is typechecked in strict mode, and every supported language must have a translation table (#243).
- Added tooling for a gradual TypeScript migration: TypeScript files are linted and strictly typechecked, and new source files must be TypeScript (#245).

## [1.24.0] — 2026-10-24

### Added

- Sensor card graphs can show bars instead of a line, over 1 hour to 30 days, with average, min, max or change per bar; change on an energy meter gives consumption per bar (#241).
- Page tabs have five styles (pill, segmented, underline, minimal, expand), three sizes, an accent colour for the active page and icon and uppercase options under Layout → Page tabs (#241).
- The large Android TV card has an off state with a power button (#241).
- The energy cost card shows the month total on the small card and a month forecast on the large card (#241).
- Duplicate dashboard cards with independent settings (#239).

### Changed

- Sensor card graphs reach the card edges, like the weather card (#241).
- Dialogs open faster, and dashboard, editing and weather animations are calmer (#241).
- Improved theme-aware backgrounds, keyboard navigation, focus visibility, and Chinese translations; load person maps on demand (#239).
- Updated production and development dependencies, including Vite 8.3.5 and ip-address 10.7.4 (#236, #237, #238, #240).

### Fixed

- Logging out now signs out every open dashboard tab instead of being undone by another tab (#241).
- An expired Home Assistant login shows the log-in prompt instead of the setup wizard, also when it is rejected at startup (#241).
- Settings sync remembers the last synced revision, so a reload applies newer server settings or reports a real conflict (#241).
- The connection to Home Assistant retries with increasing delays after it is lost (#241).
- Home Assistant persistent notifications no longer pop up on the dashboard (#241).
- Require an explicit choice for settings sync conflicts and preserve newer settings on publish targets (#239).

### Security

- The server only validates logins against configured Home Assistant addresses. Docker installs must set `TUNET_INTERNAL_HA_URL` (and optionally `TUNET_INTERNAL_HA_FALLBACK_URL`); without it, profiles and settings sync return 503. The add-on has matching `internal_ha_url` options for direct-port access; sidebar access needs no change (#241).
- Encrypted profiles and settings are never overwritten or silently dropped: the server checks the encryption key at startup and returns 503 for rows it cannot decrypt (#241).

## [1.23.0] — 2026-10-11

### Added

- Added a Spanish (es-ES) translation (#224).

### Changed

- Updated React to 19.3, along with lucide-react, hls.js, home-assistant-js-websocket, react-router-dom, and ws (#220).
- Updated build and test tooling, including Vite 8.3, Vitest 5.0.3, and jsdom 30.1 (#217).

### Fixed

- A new device now picks up dashboard settings already saved on the server instead of starting empty (#225).

### Security

- Updated proxy-addr, shell-quote, and source-map-js to resolve dependency security alerts (#226, #227, #228).

## [1.22.2] — 2026-10-10

### Fixed

- Fixed a crash when rendering MDI icons with custom styles in React 19 (#223).

## [1.22.1] — 2026-09-30

### Changed

- Simplified custom card settings and kept scene and action cards consistent with the standard sensor layout (#218).
- Custom action text now appears for button, icon, and whole-card actions, with buttons that fit narrow mobile cards.

### Fixed

- Editing action text now replaces old on/off labels, and unsupported action targets cannot be activated.

### Security

- Updated ip-address, js-yaml, and brace-expansion to resolve dependency security alerts (#212, #219, #221).

## [1.22.0] — 2026-09-30

### Added

- Added flexible entity cards: place the same entity on a page more than once and give each card its own name, subtitle, icon, status source, layout, and tap action.
- Added card actions for entity cards: open details, toggle, turn on or off, activate a scene, run a script, press a button, or call any Home Assistant action, with progress and confirmation feedback.
- Added an Apple TV card and popup with media controls, an optional remote, linked speakers, and a tap action.
- Added power buttons with progress feedback to climate and Apple TV cards, plus a tap action setting to open details or toggle power.

### Changed

- Rebuilt the sensor card editor into Content, Status, Appearance, and Action sections, with a live preview beside the settings on wide screens. Options only appear when they apply.
- Lights, climate devices, and buttons can now be added as sensor cards. Existing sensor cards keep working.
- Climate power buttons fall back to setting the HVAC mode when a device cannot be turned off directly.

### Fixed

- Fixed Escape closing a whole dialog instead of only the dropdown menu that was open.

## [1.21.3] — 2026-09-08

### Changed

- Made mobile connection warnings quieter and restarted the reconnect grace period when returning to the app.
- Removed the press-to-shrink effect while swiping weather cards.

### Fixed

- Show expired-login warnings immediately and keep them visible when the app resumes.

## [1.21.2] — 2026-09-08

### Changed

- Updated production and development dependencies (#208, #209) and the release action (#204).

### Security

- Updated qs to 6.16.0 to fix two denial-of-service vulnerabilities (#207).

### Fixed

- Fixed weather forecast toggle prop types so CI type checking passes.

## [1.21.1] — 2026-08-21

### Changed

- Added an animated swipe between current weather and forecast views, with responsive layouts for small, large, and wide mobile cards.
- Polished the light popup, calendar popup, and media-page editing experience.

### Fixed

- Restored go2rtc and MSE camera playback with reliable Home Assistant stream fallback (#164).
- Fixed rapid card-setting changes being overwritten in Firefox.

## [1.21.0] — 2026-08-20

### Added

- Added up to two configurable climate mode shortcuts, with Off and Heat as useful defaults when supported.
- Added automatic camera source fallback across Home Assistant WebRTC and HLS, go2rtc, MJPEG, and signed snapshots (#140, #164).

### Changed

- Refined dashboard navigation, header controls, mobile badges, and overview-page layouts.
- Reworked the media chooser to discover favorites, playlists, and libraries across Sonos, Music Assistant, and standard media players.
- Adapted the Emby media popup for phones and gave climate shortcuts a quieter, neutral selected state.

### Fixed

- Improved camera card and popup reliability when a preferred live stream is unavailable (#140).
- Fixed media chooser layout shifts, duplicate close controls, and empty favorites for non-Sonos players.

## [1.20.9] — 2026-08-19

### Added

- Added per-card mobile width controls for supported dashboard cards.
- Added configurable ready and running text for script cards.

### Changed

- Redesigned the appearance, layout, and header sidebars with clearer shared controls.
- Improved automatic mobile sizing for media, climate, weather, cost, and Nordpool cards.

### Fixed

- Improved Home Assistant reconnect feedback and kept grid settings within usable device widths.
- Fixed custom card name updates and several mobile rendering details across sensor, status, lock, weather, and media cards.

## [1.20.8] — 2026-08-16

### Added

- Added optional person status text to the mobile header.

### Changed

- Moved mobile settings beside the person row and increased mobile header and navigation text sizes.
- Optimized power, climate, fan, light, car, weather, TV, and vacuum popups for phone-sized screens.

### Fixed

- Fixed PWA installation metadata when Tunet is served through Cloudflare Access.
- Improved Home Assistant reconnection after returning to the app and delayed offline or stale-data notices briefly while synchronization catches up.
- Fixed the mobile person status visibility setting and aligned the weather card icon with the other dashboard cards.

## [1.20.7] — 2026-08-13

### Added

- Added the Home Assistant add-on store icon and logo.

### Changed

- Updated better-sqlite3, express-rate-limit, lucide-react, and ws.

### Fixed

- Fixed Roborock vacuum consumables reporting remaining time as a percentage, and restored the sensor consumable reset action (#157).

### Security

- Patched advisories in ip-address, js-yaml, and react-router.

## [1.20.6] — 2026-08-05

### Added

- Added low-battery status pills with configurable thresholds and entity scoping.
- Added configurable decimal places for numeric Sensor pills.

### Changed

- Improved sensor charts with clearer summaries, labels, sizing, and accessibility.
- Improved Home Assistant connection setup and numeric unit formatting.

### Fixed

- Fixed numeric Sensor pills sometimes showing excessive decimal places.

## [1.20.5] — 2026-07-25

### Changed

- Migrated Home Assistant app build metadata into the Dockerfile and removed the unsupported `armv7` target.

### Fixed

- Restored App Store installs by updating the app base image to resolve the musl package conflict (#188).

## [1.20.4] — 2026-07-24

### Changed

- Updated production and development dependencies, GitHub Actions, and runtime versions.
- Moved CI to Node 24 and container builders to Node 26.

### Fixed

- Added native build tooling and deterministic npm installs for better-sqlite3 13.
- Updated the changed-file formatting check to parse JSON-safe filenames.

## [1.20.3] — 2026-06-08

### Changed

- Improved vacuum maintenance reset button matching so Home Assistant button entities with consumable-style names are detected more reliably.

### Fixed

- Fixed the Vacuum modal sensor reset action so maintenance resets call the Home Assistant `button.press` service again.

## [1.20.2] — 2026-05-20

### Added

- Add release notes.

### Changed

- Add release notes.

### Fixed

- Add release notes.

## [1.20.1] — 2026-05-20

### Changed

- Broadened vacuum map entity discovery to match both `camera.*` and `image.*` domains, and use friendly-name token matching for more reliable auto-detection.
- Persisted vacuum map zoom and pan position per vacuum to localStorage so the view is restored when reopening the modal.
- Cleaned map entity display names by stripping vacuum name tokens for a tidier multi-map selector.

### Fixed

- Fixed vacuum map entity matching for setups where the entity friendly name contains the vacuum name but the entity ID does not.
- Added Norwegian `kart` keyword to fallback map entity detection.
- Fixed ModernDropdown portal-aware click-outside handling so dropdown menus rendered through a portal no longer close unexpectedly.

## [1.20.0] — 2026-05-20

### Added

- Added support for native Home Assistant vacuum area cleaning. To use this, map your vacuum's native room numbers to Home Assistant Areas in the vacuum integration options (such as Roborock integration config). The dashboard will automatically detect these mappings and let you trigger cleaning for individual rooms under the "Romrein" tab.
- Added interactive Live Map Zoom overlay with full desktop/mobile pan and zoom controls (Plus, Minus, Reset).
- Added flexible room selection configuration allowing manual overrides for vacuum cleaning rooms using standard inputs.
- Integrated translation variables for controls, telemetries, and status messages in Nynorsk, Bokmål, German, English, French, Swedish, and Chinese.

### Changed

- Redesigned the Vacuum Popup Modal with a snug, content-fitted dynamic height matching panel content.
- Rewrote the History tab statistics grid into a clean, modern, extra-light typography style with uppercase tracking labels.
- Consolidated maintenance indicators into a single unified layout with thin `h-1` progress bars and low-profile confirmation reset counters.

### Fixed

- Fixed runtime ReferenceError crashes for undefined `layoutMode`, `handleStartCleaning`, and `handleStartRoomCleaning` parameters.
- Replaced incorrect SVG mappings to prevent render issues and crashes inside the active tabs.

## [1.19.0] — 2026-05-07

### Added

- Added smart Status Pills for lights that are on, open doors/windows, and open covers, including matching popups with quick actions (#143).
- Added per-pill entity scoping so smart pills can use all matches, selected entities, or all except selected.

### Changed

- Redesigned the Status Pills config modal with a cleaner split layout, flatter editor, clearer add menu, and preview-friendly controls.
- Refined the smart pill popup to better match the rest of the dashboard modals.

<p>
  <img src="public/release-assets/Pills.png" alt="Redesigned Status Pills and smart pill preview" width="430" />
</p>

## [1.18.1] — 2026-05-07

### Added

- Added a small project roadmap and closed the missing-roadmap follow-up (#151).

### Changed

- Reduced idle dashboard background work so the default theme no longer runs continuous heavy motion.
- Throttled animated visual effects and paused them more aggressively on hidden or low-power displays.

### Fixed

- Fixed the Docker healthcheck probe inside the container by using `127.0.0.1`.
- Avoided extra theme and brightness cleanup work on unrelated Home Assistant entity updates.

### Security

- Cleared the `ip-address` Dependabot advisory through the `express-rate-limit` update.

## [1.18.0] — 2026-04-30

### Added

- Added a Home Assistant Lock card with lock, unlock, and open/unlatch controls for `lock.*` entities (#148).

### Changed

- Registered Lock cards across add-card, edit, rendering, resize, visibility, and popup flows.

### Fixed

- Matched Home Assistant lock states including `open` and `opening`, and pass lock codes when a lock advertises `code_format`.
- Retried settings-sync revision conflicts when the local device has unsynced changes, instead of replacing them with stale server data.

## [1.17.0] — 2026-04-30

### Added

- Added Cards-only dashboard mode for tablet/kiosk setups, hiding the header, status pills, page navigation, Settings, Add, and Edit controls while keeping dashboard cards visible (#149).
- To enable it, open Settings, go to Header, expand Visibility, and turn on **Show only cards**. To leave cards-only mode, press `Esc` on a keyboard or long-press an empty area of the dashboard.

### Changed

- Split specialized dashboard pages into lazy-loaded chunks so the main app bundle stays under the CI size gate.

### Fixed

- Kept critical recovery UI available in cards-only mode, including connection/auth warning surfaces, so users are not locked out of setup or troubleshooting.

## [1.16.2] — 2026-04-24

### Added

- Small release preview for the refreshed Status Pills feature.
- Adds new animation presets for Status Pills.

<p>
  <img src="public/release-assets/image.png" alt="Status Pills release preview" width="430" />
</p>

### Changed

- Refined Status Pills with animation presets, expanded color choices, clearer icon-only naming, and more predictable manual heading behavior.
- Reduced unnecessary profile/settings bootstrap work when profile prefetch is intentionally disabled.

### Fixed

- Kept Status Pills heading and subtitle visibility settings stable across reopen and reload, and committed pending condition values when saving.
- Prevented newly added visible sensor and alarm pills from disappearing after save by requiring an entity selection before the pill can be saved.
- Improved Home Assistant backend auth logging and Docker fallback URL handling for easier connection troubleshooting.

## [1.16.1] — 2026-04-20

### Added

- No user-facing additions in this patch release.

### Changed

- Added PR reference for French locale support in release notes (#142).
- Expanded i18n parity coverage to include French keys and placeholders.

### Fixed

- Fixed a runtime locale mapping gap where selecting `fr` still fell back to English.
- Added missing French language options in Settings and Theme language dropdowns.

## [1.16.0] — 2026-04-20

### Added

- Added a new `lawn_mower` card type with small and large layouts, plus start/pause/dock controls.
- Added a dedicated mower popup with status, battery, zone, and quick actions.
- Added French language support (`fr`) to the dashboard locale bundle (#142).

### Changed

- Expanded card/add-flow and rendering registry support for mower entities across card creation, popups, and orchestration wiring.
- Improved Media/Sonos page UX with clearer empty states, better styling, and stronger action/accessibility labels.

### Fixed

- Restored profile/settings availability in more Docker environments by adding `host.containers.internal` as a backend Home Assistant fallback when localhost mapping is used.
- Enabled small/large resize controls for mower cards in edit mode.

## [1.15.4] — 2026-04-14

### Added

- Sensor card support for Home Assistant `select.*` and `input_select.*` entities, including option changes directly from the card or popup (#135).

### Changed

- Styled the sensor select dropdown to match the dashboard's glass dropdown controls across card and modal views.

### Fixed

- Kept long select-card names and dropdown controls inside the card bounds on compact layouts.
- Prevented repeated history CORS noise and unnecessary profile/settings retry requests when interacting with sensor select popups.

## [1.15.3] — 2026-04-11

### Added

- No user-facing additions in this patch release.

### Changed

- Updated Weather card icon CDN source to the maintained Meteocons repository path.

### Fixed

- Restored missing Weather card condition icons caused by a broken upstream `@master` CDN reference (#134).

## [1.15.2] — 2026-04-05

### Added

- New toggle in Header settings to show page pill labels on mobile (#112).

### Changed

- Edit button moved into the settings dropdown on mobile for a cleaner toolbar (#112).
- Sensor card large variant on mobile: name now renders on its own full-width row below the value, eliminating truncation (#112).
- Small sensor card gauge repositioned for better visual balance (#112).
- Haptic feedback now fires on pointer-up and is suppressed when the finger has scrolled, preventing unwanted vibration during scroll.

## [1.15.1] — 2026-04-05

### Fixed

- Downgraded eslint to v9 to fix add-on build failures caused by a peer dependency conflict (#128).

## [1.15.0] — 2026-04-05

### Added

- Battery page for monitoring all battery-powered device levels, low battery warnings, and offline tracking.
- Lights page with brightness and color controls for all light entities.
- Room Explorer page with enhanced controls and collapsible sections.
- Lava Lamp and Silk animated backgrounds.
- Toast notification system.
- PWA manifest and service worker shell.

### Changed

- Restyled page navigation pills and Add Page dropdown to match the Settings dropdown design.
- Restyled Add Page modal type tabs with icons matching the Add Card type pill design.
- Prefetch likely modals and cache build assets for faster interactions.
- Battery bar header, card material, density, and card scale options.
- Bumped dependency versions (picomatch, path-to-regexp, express-rate-limit, actions/checkout, action-gh-release).

### Fixed

- Alarm card crash in production and CSP image policy.

### Security

- Hashed access tokens in auth validation cache.
- Added CSP headers and reconnection UX with entity caching.
- Sanitized inputs, removed dead code, and hardened server routes.

## [1.14.9] — 2026-03-18

### Fixed

- Kept the Status Pills editor open while creating a new pill, so the right-side form no longer disappears during parent rerenders.

## [1.14.8] — 2026-03-16

### Changed

- Refined mobile sensor card layouts with denser spacing for toggle states, numeric headers, and compact control rows.

### Fixed

- Kept mobile sensor card titles, toggle controls, and gauge/donut/bar visuals inside the card bounds instead of overlapping or spilling out on narrow screens.

## [1.14.7] — 2026-03-10

### Added

### Fixed

- Preserved working OAuth API calls when proactive token refresh or auth-session bootstrap fails temporarily, so profile and settings requests fall back to the current token instead of surfacing a false backend outage.
- Prioritized genuine Home Assistant invalid-auth failures over later reachability errors when multiple backend validation URLs are tried, so expired tokens still return `401` and temporary network issues continue to return `503`.

## [1.14.6] — 2026-03-10

### Changed

- Improved the Updates panel layout so long update names wrap cleanly without pushing actions outside the card.

### Fixed

- Restored a clean typecheck pass by typing the API unauthorized error shape used by backend-authenticated requests.

### Security

- Restricted Supervisor ingress header trust to explicit add-on mode so standalone and generic proxy deployments no longer accept those headers by default.

## [1.14.5] — 2026-03-10

### Fixed

- Report clear error and prevent redirect loops when using an HTTP Home Assistant URL from an HTTPS dashboard (#108).

## [1.14.4] — 2026-03-09

### Fixed

- Prevent spurious logouts when the backend fails to connect to the Home Assistant URL (#106).

## [1.14.2] — 2026-03-09

### Changed

- Refreshed Home Assistant OAuth access tokens proactively for protected API calls and restored API auth from stored browser sessions during app bootstrap.

### Fixed

- Reduced repeated Home Assistant invalid-auth websocket attempts by caching rejected backend auth validations for stale tokens.
- Prevented long-running dashboards from hitting expired-session failures when settings and profile requests outlive the initial OAuth token.

## [1.14.1] — 2026-03-09

### Changed

- Restored persistent OAuth browser sessions so Home Assistant login survives closing and reopening the browser.

### Fixed

- Preserved same-browser OAuth reuse across tabs while keeping the active session cache in sync after new-tab hydration.

## [1.14.0] — 2026-03-09

### Changed

- Added internal and fallback Home Assistant URL handling for backend auth validation so protected API calls keep working in Docker and add-on deployments.
- Switched settings sync writes to revision-checked compare-and-swap updates and added immediate reconciliation after conflicts to prevent stale overwrites across tabs and devices.
- Stabilized Playwright auth/bootstrap setup and reduced flaky skips across OAuth, drag-and-drop, and modal coverage.

### Fixed

- Removed rate limiting from production asset delivery so lazy-loaded chunks no longer fail with `429` responses.
- Fixed Status Pills editor selection so clicking an already selected pill keeps the editor open.

### Security

- Hardened server-side Profiles and Settings authorization by validating Home Assistant identity on the backend instead of trusting a client-supplied user id.
- Limited OAuth token persistence to session storage and migrated old local cache entries into session scope to reduce long-lived credential exposure.

## [1.13.0] — 2026-03-05

### Added

- Added comprehensive Playwright E2E coverage for critical flows (initially 33 tests across OAuth, drag-and-drop, and modal interactions).
- Added E2E tooling and docs (`playwright.config.js`, `e2e/`, `E2E_TESTS_SETUP.md`) plus run scripts (`test:e2e`, `test:e2e:ui`, `test:e2e:headed`).

### Changed

- Wrapped all 21 dashboard card components with `React.memo()` to reduce unnecessary re-renders.
- Improved modal accessibility behavior by tightening focus handling in `AccessibleModalShell` (focus restore and open-state handling).
- Enhanced Person card UI with optional zone badge icon support and new editor toggle/translations.
- Added single-page UX option to hide the page pill outside edit mode while keeping it visible during edit mode.

## [1.12.3] — 2026-03-03

### Changed

- Improved Car/auto card popup layout by reducing map height to make room for dense sensor setups (#84).
- Fixed missing car charge-control actions in the popup when configured from Edit Card, including broader action-domain support (#84).

## [1.12.2] — 2026-03-03

### Changed

- Improved Climate card fan-speed display by normalizing fan-mode values across integrations, so non-auto modes no longer fall back to "AUTO" (#102).
- Improved Simplified Chinese translations for alarm/climate flows and corrected several machine-translated labels (#101).

## [1.12.1] — 2026-03-03

### Changed

- Improved Vacuum popup compatibility for mixed integrations with broader state-label handling and capability-aware controls.
- Added optional vacuum sensor-mapping labels/translations across supported locales.
- Removed the temporary Vacuum image-view toggle and kept the popup focused on controls and stats.

## [1.12.0] — 2026-03-02

### Changed

- **Breaking:** Split Media and SONOS into separate page types and separate card types.
- Added dedicated SONOS page creation flow and SONOS group card creation flow.
- Updated dashboard routing and card rendering so Media and SONOS are no longer treated as a single combined mode.
- Added Large Screen Media Modal improvements for a better desktop playback layout.
- Refined Room Modal visual hierarchy with unified column surfaces, improved media player row styling, and de-boxed Temp Overview rows.

## [Unreleased]

### Changed

- Mobile friendly cards - First batch: Alarm, Android TV, Car, Climate, Cover, Cost, Fan, Light, Media, Nordpool, Room, and Vacuum cards.

## [1.11.2] — 2026-03-01

### Changed

- Added Room Card door/window status support, including editor domain filter, main-entity selection, and per-card visibility toggle.
- Improved Room Card pill overflow behavior with progressive label collapse (status first, then all icon pills) to avoid third-line wrapping.
- Refined icon-only Cover/Door pill sizing so height and compact-mode transitions match the rest of the pill row.
- Fixed duplicate `vacuum.lastCleaned` translation keys in multiple locales (`en`, `nb`, `nn`, `sv`, `de`).

## [1.11.1] — 2026-03-01

### Changed

- Includes dashboard release `1.11.1`.
- Adds Simplified Chinese language support (#96).
- Adds room action buttons to the Vacuum popup for room cleaning (#85).
- Expands the Vacuum popup with more sensors (#85).

## [1.11.0] — 2026-02-28

### Changed

### Added

### Changed

- Improved Room Card visual system with responsive pill sizing, wrap-aware compact fallback, and cleaner borderless pill styling.
- Updated Room Card active-device counting to exclude lights from the active devices pill.
- Expanded Room Card editor options and defaults (including icon watermark toggle and persisted room display behaviors).
- Improved runtime resilience for stale lazy-loaded chunk hashes via server-side asset fallback mapping.
- Updated Room-related translations across supported locales.

## [1.9.0] — 2026-02-25

### Added

- Popup trigger automation in Edit Card with rule-based opening on false→true condition transitions.
- Per-trigger cooldown (minimum 10s) and optional auto-close timeout for trigger-opened popups.

### Changed

- Improved trigger stability with startup/redeploy suppression and first-observation baseline to avoid accidental opens.
- Refined Edit Card UX for Conditional Visibility and Popup Trigger with grouped dropdown-style logic sections.
- Updated light-popup trigger routing to resolve valid `light.*` entities more reliably.
- Updated translations for popup trigger controls and labels across supported locales.

## [1.8.1] — 2026-02-24

### Changed

- Release metadata sync.

## [1.8.0] — 2026-02-23

### Added

- Alarm Card (BETA) with dedicated `alarm_control_panel` support.
- Alarm details modal with action list and PIN confirmation flow.
- Quick-action PIN modal with touch-friendly keypad and explicit check-to-confirm UX.

### Changed

- Refined alarm state visuals with shield-based state icons and improved status styling.
- Updated alarm action layout to a simpler one-column interaction model.
- Shortened alarm-related i18n labels across supported languages for compact UI display.
- Improved runtime resilience for stale lazy-loaded chunks via client recovery and stricter HTML cache behavior.
- Kept app/add-on release metadata synchronized for lockstep versioning.

### Fixed

- Wrong PIN submission now clears PIN input fields for safer retry behavior.
- Alarm code requirement flow now better matches Home Assistant semantics (`code_arm_required` handling).

## [1.7.2] — 2026-02-23

### Changed

- Release metadata sync.

## [1.7.1] — 2026-02-23

### Added

- Added settings sync enhancements for multi-device workflows: revision-select load, publish to selected targets, known-device cleanup, and logical per-device naming.
- Added compact dashboard import/export actions directly in the saved profiles section.

### Changed

- Aligned Media Page volume controls with Media modal controls (step up/down, mute, and matching compact layout).
- Improved release hygiene with safe removal of verified unused barrel files/exports.

### Fixed

- Prevented transient “Missing entity” card flashes during page reload by delaying missing-entity rendering until entity sync has stabilized.

## [1.7.0] — 2026-02-22

### Added

- **Visual Overhaul**: Introduced "High-End Glass" aesthetic with refined gradients and glassmorphism.
- **Dynamic Typography**: Implemented a modern typographic scale with thin, elegant fonts for data display.
- **Micro-interactions**: Added subtle animations and hover effects to all interactive elements.
- **Smoother Charts**: Enhanced Sparklines and Weather Graphs with cubic bezier curves and improved gradients.
- **New Typography**: Updated all major data-heavy cards (Sensor, Climate, Energy, etc.) to use lighter font weights for a premium feel.
- **Documentation**: Comprehensive update to README features and card documentation.

### Changed

- Standardized typography hierarchy across all cards:
  - Large data values use `font-thin` / `text-4xl` or `text-5xl`.
  - Labels use `text-xs`, `uppercase`, `tracking-widest`, and `font-bold`.
- Adjusted Energy Cost card layout to bring values closer to their context lines.
- Refined gradients on chart components for better visual integration.

## [1.6.2] — 2026-02-21

### Added

- Added accent-highlighted selection styling across Add Card flows (card type chips, entity selections, and selected badges).

### Changed

- Updated Add Card and Add Page primary actions to use accent-colored CTA styling for clearer selection and confirmation.
- Improved Add Card modal visual consistency for selected states, including room, weather, Android TV, calendar, cost, nordpool, and spacer options.

### Fixed

- Fixed edit-overlay resize action to follow theme accent color instead of hardcoded purple.
- Resolved release-blocking lint `no-undef` issues (`sessionStorage`, `confirm`, `Blob`, and `HTMLInputElement` references).
- Refactored multiple modal/chart/card components to avoid conditional hook-order warnings in low-risk paths.

## [1.6.1] — 2026-02-21

### Fixed

- Fixed Person popup units not following HA configuration (Imperial/Metric switching) ([#66](https://github.com/oyvhov/Tunet/issues/66)).
- Fixed logic where lights always showed brightness ([#64](https://github.com/oyvhov/Tunet/issues/64)).

### Changed

- Redesigned Person popup to align with Car modal aesthetics (glassmorphism/rounded) ([#65](https://github.com/oyvhov/Tunet/issues/65)).
- Implemented strict sensor configuration for Person popups (no more unconfigured "ghost" sensors).
- Dynamic map layout in Person popup: map expands to full width when no sensors are present.
- Improved Editor experience for Person card: unrestricted entity selection and removed count badges.

## [1.6.0] — 2026-02-20

### Changed

- Added PIN-protected settings/edit lock flow, including touch-friendly numeric unlock popup and keyboard-focused PIN entry.
- Improved Person popup with larger responsive desktop layout and configurable info blocks (battery, last updated, telemetry, distance from home).
- Updated Person popup map behavior and desktop composition to prioritize map visibility while keeping info controls accessible.
- Added new Person edit settings for optional info visibility and zone emphasis.
- Made WeatherTemp graph color limits unit-aware in both card rendering and Edit Card slider when switching Metric/Imperial.

### Fixed

- Climate card and climate modal now correctly follow Home Assistant unit-system changes in `follow_ha` mode (Imperial ↔ Metric).
- Person popup last-updated timestamp formatting now renders consistently without locale punctuation artifacts.

## [1.5.1] — 2026-02-19

### Changed

- Improved camera handling with a more robust fallback chain (WebRTC → Home Assistant stream → snapshot) across card and modal flows.
- Added camera stream-engine configuration in the card editor and wired settings through modal orchestration.
- Updated Add Card/Add Page/Edit Card modal styling to remove bright blue accents in favor of the existing muted glass theme.

### Fixed

- Restored generic camera behavior to always attempt Home Assistant stream before snapshot fallback when direct stream support is unavailable.
- Added missing camera-related translation keys across supported locales.

## [1.5.0] — 2026-02-19

### Changed

- Release metadata sync.

## [1.4.0] — 2026-02-19

### Added

- New dedicated fan card with direct on-card controls for speed, oscillation, and direction.
- New fan details modal with strict Home Assistant feature-flag support for power, speed, oscillation, direction, and presets.
- Added fan card type support in Add Card flow and rendering registry.

### Changed

- Improved fan card layouts for both large and small sizes with cleaner climate-aligned typography and spacing.
- Added edit-modal option to disable fan icon animation (`fan.disableAnimation`).
- Updated icon exports/mapping for fan direction and oscillation interactions.

### Fixed

- Fixed fan card crash caused by undefined oscillation capability reference.
- Fixed fan card feature-bitmask mapping to match Home Assistant fan feature flags.
- Restored/ensured edit-mode resize support for fan cards.
- Restored on-card delete button visibility for fan cards in edit mode.
- Expanded fan i18n coverage and parity checks across supported locales.

## [1.3.3] — 2026-02-18

### Changed

- Release metadata sync.

## [1.3.2] — 2026-02-18

### Added

- Camera cards now support live stream preview with snapshot fallback, plus configurable auto-refresh modes (interval or motion-triggered) and motion sensor selection.
- Calendar cards gained Outlook-style week time-grid view enhancements with responsive layout and multi-column support.
- Add Card flow for Calendar now allows selecting calendar entities up front when creating a new calendar card.

### Changed

- Status Pills media/sonos data-source filtering UX now includes clearer included/excluded previews and compact list behavior for large player sets.
- Media and Sonos count display now uses badges for active playing-player counts.

### Fixed

- Media popup opened from pills now scopes to active media players only.
- Sonos pill defaults and migration handling now ensure clickable/count options behave consistently for new and existing pills.
- Calendar selection list in Add Card no longer flickers during live entity updates.
- Added missing German camera translation keys and improved motion refresh to trigger only on inactive→active state transitions.

## [1.3.1] — 2026-02-17

### Fixed

- Status Pills configurator: stabilized Icon and Data Source pickers to avoid layering/interaction regressions in the modal editor.
- Improved inline picker behavior with reliable outside-click close handling and consistent open/reset state.

### Changed

- Updated release metadata and synchronized application/add-on versioning to `1.3.1`.

## [1.3.0] — 2026-02-17

### Added

- Status Pills configurator enhancements: per-pill unit source (`Home Assistant` or custom override), conditional toggle support, and improved mobile editing flow.
- Real-time preview for Status Pills in the configurator using current pill settings.

### Changed

- Refined Status Pills configurator UX with improved left/right pane consistency, cleaner section grouping, and better large-list usability.
- Improved modal visual consistency to match other dashboard popups.

### Fixed

- Conditional visibility now resolves entity IDs reliably across card types, including mapped/special-card entity keys.
- Media group cards now correctly apply visibility conditions.
- Custom page named `lights` no longer disappears after refresh and now restores correctly from profiles.

## [1.2.1] — 2026-02-17

### Added

- Conditional card visibility builder in Edit Card modal with support for state, not-state, numeric, and attribute rules.
- Multi-rule visibility logic (AND/OR) with optional per-rule duration and entity targeting.

### Changed

- Unified visibility condition evaluation in shared utilities for cards and status pills.
- Added/updated translations for visibility configuration in English, Bokmål, Nynorsk, and Swedish.

### Fixed

- Card hide/show logic now consistently respects configured visibility conditions, including mapped entity IDs.

## [1.2.0] — 2026-02-17

### Added

- Sonos favorites browsing and play support from media browse results.
- Music Assistant browse integration for playlists and library choices.
- Cover artwork display mode for Media cards (selectable in Edit Card).

### Changed

- Media Page Sonos workflow with improved player selection, grouping, and media picker tabs.
- Improved responsive behavior for compact media controls and small vacuum cards.

### Fixed

- Media card settings wiring for artwork mode and edit modal visibility.
- Sonos detection and favorites fallback handling across media surfaces.

## [1.1.0] — 2026-02-16

### Changed

- **BREAKING**: Synchronized application and addon versions to move in lockstep
- Graduated from beta status to stable release
- Unified version numbering across all components

### Migration

- Both the application and Home Assistant addon now use the same version number
- This ensures consistency and easier tracking of releases

## [1.0.0-beta.19] — 2026-02-16

### Changed

- Release metadata sync.

## [1.0.0-beta.18] — 2026-02-16

### Changed

- Release metadata sync.

## [Unreleased]

### Added

- Spacer/Divider card type now supports full-width layout mode, heading alignment (left/center/right), and inline divider heading rendering.

### Changed

- Add Card modal now includes a working Spacer/Divider variant selector and applies the selected variant when adding.
- Divider defaults are now applied at creation (full row width, standard 40px height, centered heading alignment).
- Edit-mode overlay controls adapt better for low-height divider/spacer cards.

### Fixed

- Spacer/Divider card settings now persist correctly through Profiles snapshot save/load.
- Fixed Add Card variant state sync where Spacer/Divider selection could be overridden and always insert Divider.

## [1.0.0-beta.17] — 2026-02-15

### Changed

- Release metadata sync.

## [1.0.0-beta.16] — 2026-02-15

### Fixed

- Room card visibility toggles now correctly control lights, temperature, motion, humidity, and climate sections.
- Authentication now persists after closing/reopening the web app for both OAuth and long-lived token modes.

### Changed

- Optimized MDI icon loading by moving icon path lookup behind the backend API to reduce browser bundle weight.
- Improved edit-toolbar UX labels/icons and aligned translated connection/system labels across the UI.

## [1.0.0-beta.15] — 2026-02-15

### Fixed

- Profile loading now preserves and repairs page navigation data when profile snapshots are incomplete.
- Prevents dashboards from collapsing to only the Home tab after loading malformed/partial profiles.
- Home Assistant auth sessions now persist correctly after closing and reopening the web page (OAuth and long-lived token modes).

### Changed

- Added a small Profiles-tab summary message when fallback page recovery is applied during profile load.

## [1.0.0-beta.14] — 2026-02-15

### Added

- Home Assistant camera cards with live preview tiles and a dedicated popup stream/snapshot modal.
- Camera card type support in Add Card flow, renderer dispatch, modal orchestration, and card settings persistence.

### Changed

- Updated translations for camera-card labels and modal actions across English, Nynorsk, Bokmål, and Swedish.
- Expanded card utility coverage for camera card removability/visibility handling.

## [1.0.0-beta.13] — 2026-02-14

### Changed

- Release metadata sync.
- Responsive grid and compact-card layout improvements that resolve issue #13.

## [1.0.0-beta.12] — 2026-02-14

### Changed

- Release metadata sync.

## [1.0.0-beta.11] — 2026-02-14

### Changed

- Release metadata sync.

## [1.0.0-beta.10] — 2026-02-14

### Fixed

- Android TV card service calls now use the correct Home Assistant connection wrapper.
- Connection auth flow now respects selected auth method (OAuth vs token) without stale-token override.
- Temp-history staggered fetch timers are now cleaned up correctly on unmount/update.
- Add Card no longer allows mixed stale selections across card types.
- Android TV Add Card now uses the same footer add-action pattern as other card types.
- Header font selection now applies correctly from the saved settings key.
- Clock size at 100% now follows header text size baseline, and clock is aligned to heading row only.

## [1.0.0-beta.9] — 2026-02-14

### Added

- **Home Assistant Add-on support** with Ingress integration
- Add-on Dockerfile, config.yaml, build.json, run.sh, DOCS.md, CHANGELOG.md
- Repository manifest (repository.yaml) for HA add-on store
- Ingress URL auto-detection in ConfigContext (token-only onboarding for add-on users)
- X-Ingress-Path stripping middleware in Express server
- HashRouter for correct asset loading behind Ingress proxy
- Provider key remount to ensure fresh credentials after onboarding
- URL hash ↔ activePage sync for deep linking

### Changed

- Vite `base` set to `./` for relative asset paths
- `profileApi.js` uses relative `./api` base for Ingress compatibility
- ConfigModal hides URL/OAuth fields in Ingress mode
- `haClient.js` strips trailing `/api` to prevent double `/api/api/websocket`
- Docker container uses port 3002 by default
- REST history fetch allows optional token (Ingress uses session cookie)

### Removed

- Unused `createIngressAuth` helper
- `SKIP_POSTBUILD` guard in postbuild.js (Docker-not-found handled gracefully)
- Native build tool dependencies (python3, make, g++) from main Dockerfile

## [1.0.0-beta.8] — 2026-02-13

### Added

- Server-side profile storage with Express + SQLite backend
- Profiles tab in System modal: save, edit, load, delete dashboard profiles
- Start Blank Dashboard option with confirm dialog
- Logged-in HA user display in System connection tab
- Welcome screen shortcut to load a saved profile

### Changed

- Throttled entity updates for better render performance
- Light slider now works when light is off (sends turn_on with brightness)
- Refactored slider components: interaction when off, deprecation fixes

### Fixed

- Media player card registry signature mismatch
- SensorCard hook ordering
- Missing Plus icon import in App.jsx
- Various code review fixes (#3–#10)

## [1.0.0-beta.7] — 2026-02-13

### Added

- Blind/Cover card with visual slider (vertical + horizontal)
- On/Off toggle for "Return to Home" inactivity setting

### Changed

- Reorganized `src/components` into `cards/`, `charts/`, `effects/`, `pages/`, `sidebars/`, `ui/`
- Reorganized config, icons, styles, utils into dedicated folders with barrel exports

### Fixed

- Cover card horizontal drag direction
- Slider handle visibility at 0% and 100%

## [1.0.0-beta.6] — 2026-02-12

### Changed

- **Default Language**: Changed default language from Norwegian (nn) to English (en).

## [1.0.0-beta.5] — 2026-02-10

### Added

- **Sidebars**: New Theme, Layout, and Header sidebars with compact tab switching
- **Settings Menu**: Compact settings dropdown with quick access to sidebars
- **Todo**: Todo card type, todo modal, and Home Assistant todo helpers
- **Page Reorder**: Drag-and-drop page ordering in edit mode

### Changed

- **Header Editor**: Moved from modal to sidebar for live preview
- **Grid Spacing**: Split grid gap into horizontal and vertical controls
- **Slider Accent**: Default slider accent now follows theme accent color
- **Translations**: Added missing i18n keys for new controls

### Fixed

- **Nynorsk Labels**: Ensured header/layout tab labels fall back correctly

## [1.0.0-beta.4] — 2026-02-08

### Added

- **Header Editor Redesign**: Side-drawer modal with live dashboard preview (matches Layout tab pattern)
- **Font Customization**: Font weight (Thin/Light/Normal/Medium/Bold) selector
- **Letter Spacing Control**: Four-level letter spacing selector (Tight/Normal/Wide/Extra Wide)
- **Font Style Options**: Normal/Italic/UPPERCASE toggle controls
- **Clock Format Control**: 24-hour vs 12-hour (AM/PM) format selector
- **Clock & Date Size Sliders**: Independent size controls (0.5x–2.0x) for clock and date elements
- **Accordion Sections**: Header editor organized into Typography, Style, Clock, and Visibility sections
- **Reset Buttons**: Individual reset buttons for each modified setting

### Changed

- **Header Layout**: Restructured from absolute positioning to flex layout
  - Heading and clock now aligned at same Y coordinate (top)
  - Date positioned below heading, shares same left X coordinate
  - Improved responsive alignment and visual consistency
- **Font Selector**: Replaced ModernDropdown with compact 2-column grid (fits narrow drawer)
- **Drawer Background**: Use solid `--modal-bg` instead of `--card-bg` gradient (card transparency no longer affects drawer)
- **Header Editor**: Full-height side-drawer that slides from right edge

### Fixed

- **Card Transparency Independence**: Header editor drawer no longer affected by card transparency setting
- **i18n Synchronization**: Added missing keys to Norwegian translation file (nn.json)
- **M3Slider Touch**: Refined touch handling for better responsiveness

## [1.0.0-beta.3] — 2026-02-07

### Added

- ESLint v9 flat config (`eslint.config.js`)
- GitHub Actions CI pipeline (`.github/workflows/build.yml`)
- Internationalization (i18n) for all UI strings (English + Nynorsk)
- `.prettierrc` and `.editorconfig` for consistent formatting
- `CONTRIBUTING.md` with contribution guidelines
- `SETUP.md` with detailed project setup instructions
- Basic smoke tests with Vitest
- GitHub issue and PR templates

### Changed

- Renamed Docker container from `hassen-dashboard` to `tunet-dashboard`
- Removed deprecated `version` key from `docker-compose.yml`
- Translated all code comments from Norwegian to English
- Rewrote `SETUP.md` — removed personal paths, updated project structure
- Replaced personal device names in Android TV card with generic detection
- Extracted reusable components (`MissingEntityCard`, `ModalSuspense`, `CarCard`, `VacuumCard`, `LightCard`, `MediaCards`, `PersonStatus`)
- Extracted hooks (`useModals`, `useSmartTheme`, `useTempHistory`)
- Extracted utilities (`cardUtils`, `gridLayout`, `cardActions`, `nordpoolUtils`)
- Extracted `AddCardContent` modal and `dashboard.css`
- Moved constants to `src/constants.js`
- App.jsx reduced from ~3,555 to ~1,920 lines (−46%)

### Fixed

- Duplicate `FaWater` key in icon map
- Self-assignment no-ops in Android TV components
- Missing `resolveCarSettings` function after extraction
- React key warnings in list renderers

## [1.0.0-beta.2] — 2026-01-15

### Added

- Android TV linked media players support (Emby/Jellyfin integration)
- Edit card modal UI cleanup

## [1.0.0-beta.1] — 2026-01-10

### Added

- Initial public release
- React 18 + Vite dashboard for Home Assistant
- Real-time WebSocket entity updates via `window.HAWS`
- Glassmorphism theme system with 10+ themes
- Drag-and-drop card reordering
- Multi-page layout with custom pages
- Climate, light, media, calendar, weather, energy, and sensor cards
- Nordpool electricity price integration
- Car/EV dashboard card
- Status pills with conditional visibility
- Onboarding wizard for first-time setup
- Docker support with multi-stage build
