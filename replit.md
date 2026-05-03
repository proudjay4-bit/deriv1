# Deriv Bot

## Overview

Deriv Bot is a web-based automated trading platform that allows users to create trading bots without coding. The application uses a visual block-based programming interface (powered by Blockly) to let users design trading strategies. Users can build bots from scratch, use quick strategies, or import existing bot configurations. The platform supports both demo and real trading accounts through the Deriv trading API.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Framework
- **React 18** with TypeScript as the primary UI framework
- **MobX** for state management across the application
- Stores are organized in `src/stores/` with a root store pattern that aggregates domain-specific stores (client, dashboard, chart, run-panel, etc.)

### Build System
- **Rsbuild** as the primary build tool (modern, fast bundler)
- Webpack configuration available as fallback
- Babel for transpilation with support for decorators and class properties

### Visual Programming
- **Blockly** library for the drag-and-drop bot building interface
- Custom blocks and toolbox configurations for trading-specific operations
- Workspace serialization for saving/loading bot strategies

### Trading Integration
- **@deriv/deriv-api** for WebSocket-based communication with Deriv trading servers
- Real-time market data streaming and order execution
- Support for multiple account types (demo, real, wallet-based)

### Authentication
- OAuth2-based authentication flow with OIDC support
- Token Management Backend (TMB) integration for enhanced session handling
- Multi-account support with account switching capabilities

### Charting
- **@deriv/deriv-charts** for displaying market data and trade visualizations
- Real-time chart updates during bot execution

### PWA Support
- Service worker for offline capabilities
- Installable as a Progressive Web App on mobile devices
- Offline fallback page

### Internationalization
- **@deriv-com/translations** for multi-language support
- CDN-based translation loading with Crowdin integration

### Analytics & Monitoring
- **RudderStack** for event tracking and analytics
- **Datadog** for session replay and performance monitoring
- **TrackJS** for error tracking in production

## External Dependencies

### Deriv Ecosystem Packages
- `@deriv-com/auth-client` - Authentication client
- `@deriv-com/analytics` - Analytics integration
- `@deriv-com/quill-ui` / `@deriv-com/quill-ui-next` - UI component library
- `@deriv-com/translations` - Internationalization
- `@deriv/deriv-api` - Trading API client
- `@deriv/deriv-charts` - Charting library

### Cloud Services
- **Cloudflare Pages** - Deployment platform
- **Google Drive API** - Bot strategy storage and sync
- **LiveChat** - Customer support integration
- **Intercom** - In-app messaging (feature-flagged)
- **GrowthBook** - Feature flag management
- **Survicate** - User surveys

### Third-Party Libraries
- `blockly` - Visual programming blocks
- `mobx` / `mobx-react-lite` - State management
- `react-router-dom` - Client-side routing
- `formik` - Form handling
- `@tanstack/react-query` - Server state management
- `js-cookie` - Cookie management
- `localforage` - Client-side storage
- `lz-string` / `pako` - Compression utilities

## Recent Changes

### Free Bots Feature (December 2025)
- Added Free Bots page with 12 pre-built trading bot templates
- Bot cards display with category filtering (Speed Trading, AI Trading, Pattern Analysis, etc.)
- Click-to-load functionality that imports bot XML into Bot Builder
- Responsive card design with hover effects and loading states
- Bot XML files stored in `/public/bots/` directory
- Files: `src/pages/free-bots/index.tsx`, `src/pages/free-bots/free-bots.scss`

## Replit Migration Notes

### Compatibility Fixes Applied
- **rsbuild config**: Moved `source.alias` to `resolve.alias` (deprecated in rsbuild 1.7.5), added SWC transform rules for `@deriv-com/*` packages to handle ESM/CJS interop
- **@deriv-com/translations patch**: `dist/chunk-CzZxQCTN.js` — replaced `throw Error(...)` with `return {}` to fix rolldown CJS shim that fails in browser ESM context
- **@deriv-com/translations patch**: `dist/jsx-runtime-22qKqdB2.js` — replaced bundled React 19 jsx-runtime with a shim re-exporting from project's React 18 `react/jsx-runtime`
- **@deriv/quill-icons shims**: `node_modules/@deriv/quill-icons/dist/esm/react/Illustration/index.js` — re-exports the real `forwardRef`-wrapped Illustrative icons (default exports) under the `DerivLight*` names that `src/pages/dashboard/cards.tsx` imports. Maps: DerivLightLocalDeviceIcon/MyComputerIcon → IllustrativeComputerIcon, DerivLightGoogleDriveIcon → IllustrativeNetworkIcon, DerivLightBotBuilderIcon → IllustrativeSoftwareDevelopersIcon, DerivLightQuickStrategyIcon → IllustrativeOptionsIcon, DerivLightFreeBotIcon → IllustrativeChartsIcon, DerivLightLoadBotIcon → IllustrativePlatformsIcon, DerivLightSaveBotIcon → IllustrativeRecordIcon, DerivLightRunBotIcon → IllustrativeMobileIcon, DerivLightUserErrorIcon → IllustrativeCriticalIcon, DerivLightEmptyCardboardBoxIcon → IllustrativeBasketIcon
- **@deriv/quill-icons main index**: Added `DerivLightDeclinedPoaIcon` shim to `dist/esm/index.js`
- **Loading performance fix** (`src/app/app-content.jsx`): Changed `setIsLoading(true)` → `setIsLoading(false)` in the `[is_api_initialized]` effect so the dashboard renders immediately after `init()` instead of blocking on `retrieveActiveSymbols()`. Active symbols load in the background. Also added a 20-second `is_api_initialized` fallback and a 10-second hard timeout in `changeActiveSymbolLoadingState` to prevent infinite loading if the WebSocket is slow.
- **TMB Firebase fetch timeout** (`src/app/app-root.tsx`): The `isTmbEnabled()` function fetches `app-config-prod.firebaseio.com` which hangs/CORS-blocks in the Replit environment, preventing `is_tmb_check_complete` from ever becoming `true` (which in turn prevents the 5-second API init fallback from ever starting). Fixed by wrapping the call in `Promise.race([isTmbEnabled(), new Promise(resolve => setTimeout(() => resolve(false), 3000))])` so Firebase slowness never blocks the app.

### Authentication
The app uses Deriv's own OAuth2/OIDC system (`@deriv-com/auth-client`). This is NOT standard external auth — it is domain-specific to the Deriv trading ecosystem and should NOT be replaced with Replit Auth.

### Dev Server
- Port: 5000 (configured in rsbuild.config.ts and .replit)
- Command: `npm run start` (rsbuild dev -o)
- Allowable hosts: all (host: 0.0.0.0)

### Optional Environment Variables
These are optional and only needed for full feature access:
- `GD_CLIENT_ID`, `GD_APP_ID`, `GD_API_KEY` — Google Drive integration
- `TRACKJS_TOKEN` — Error tracking
- `DATADOG_APPLICATION_ID`, `DATADOG_CLIENT_TOKEN` — Monitoring
- `RUDDERSTACK_KEY` — Analytics
- `GROWTHBOOK_CLIENT_KEY`, `GROWTHBOOK_DECRYPTION_KEY` — Feature flags
- `REMOTE_CONFIG_URL` — Remote config
## Bot Builder Extraction (in progress)

Goal: extract Bot Builder as a reusable React package consumable by other projects.

### T001 (DONE) — Foundation: skeleton moved to `packages/bot-builder/`
- Created `packages/bot-builder/` with own `package.json`, `tsconfig.json`, `src/index.ts`.
- Moved `src/external/bot-skeleton/` → `packages/bot-builder/src/skeleton/` (Blockly engine, custom blocks, trade engine, API base, utils — ~all engine code).
- Path aliases: `@deriv/bot-builder` and `@deriv/bot-builder/skeleton[/*]` registered in both `tsconfig.json` (paths) and `rsbuild.config.ts` (resolve.alias).
- All consumer imports rewritten from `@/external/bot-skeleton` → `@deriv/bot-builder/skeleton` across the main app and one self-import inside the skeleton itself.
- Verified: build passes, Bot Builder tab loads, Blockly workspace initializes.

### T002 (TODO) — Move UI page + bot-only stores + bot-only components into the package
### T003 (TODO) — Define `<BotBuilderProvider>` DI boundary; replace `useStore`/`client_store` reads
### T004 (TODO) — Smoke test + finalize docs
