# Obsidian Beautitab - Developer Documentation

> **Note to End Users**: This README is intended for developers who wish to understand the inner workings of the Beautitab plugin, contribute to its development, or fork it for their own use. For installation and basic usage instructions, please refer to the [Community Plugins page](https://obsidian.md/plugins?id=beautitab).

## 1. Technical Introduction

**Obsidian Beautitab** is a plugin that replaces the standard "New Tab" view in Obsidian with a customizable, React-based dashboard. It provides features such as:
-   **Dynamic Backgrounds**: Rotates based on themes, seasons, or custom user inputs.
-   **Time & Greeting**: Displays current time and a personalized greeting.
-   **Search Integration**: Quick access to Obsidian's search or other search plugins (e.g., Omnisearch).
-   **Recent Files & Bookmarks**: Displays recently modified files and bookmarked items.
-   **Quotes**: Fetches inspirational quotes from an external API or user-defined list.

Technically, the plugin bridges the **Obsidian Plugin API** (imperative, backbone) with a **React Application** (declarative, UI). It uses a custom `Observable` pattern to synchronize settings between the plugin instance and the React components in real-time without requiring a full reload.

---

## 2. Architecture Overview

The architecture follows a unidirectional data flow for settings, while the UI manages its own ephemeral state (like the current time or fetched quote).

```mermaid
graph TD
    A[main.ts (Plugin Entry)] -->|Loads Settings| B[Observable (State Manager)]
    A -->|Registers View| C[ReactView (Obsidian FileView)]
    B -->|Passes Observable| C
    C -->|Mounts| D[React Root (App.tsx)]
    B -->|Subscribes| D
    D -->|Renders UI| E[Components (Time, Search, Background)]
    D -->|Updates| F[Local State (Quote, Time)]
```

1.  **Plugin Entry (`main.ts`)**: Initializes the plugin, loads settings from `data.json`, and watches for layout changes to inject the custom view into empty tabs.
2.  **State Management (`Observable.ts`)**: A lightweight implementation of the Observer pattern. It holds the `settings` object. When settings change in the Obsidian settings tab, the `Observable` notifies subscribers (the React App).
3.  **View Layer (`ReactView.tsx`)**: Extends Obsidian's `FileView`. It acts as the container for the React application. It handles the lifecycle (`onOpen`, `onClose`) of the React root.
4.  **UI Layer (`App.tsx`)**: The main React component. It subscribes to the `Observable` to get the latest settings and uses standard React hooks (`useEffect`, `useState`) for UI logic.

---

## 3. Project Structure

The project is organized to separate the Obsidian-specific logic (in `src`) from the React UI logic (in `React`).

```text
.
├── main.ts                 # Plugin entry point (Obsidian API interaction)
├── esbuild.config.mjs      # Build configuration (bundling, SASS, static files)
├── manifest.json           # Plugin metadata (ID, version, etc.)
├── styles.scss             # Global styles (SASS)
├── React/                  # React Application Code
│   ├── Components/         # UI Components
│   │   └── App/            # Main Dashboard Component
│   ├── Context/            # React Contexts (e.g., ObsidianApp access)
│   └── Utils/              # UI-specific utilities (Date, Backgrounds, Quotes)
└── src/                    # Plugin Source Code
    ├── ChooseImage.../     # Modal for selecting vault images
    ├── ChooseSearch.../    # Modal for selecting search providers
    ├── ConfirmModal/       # Generic confirmation modal
    ├── CustomQuotes.../    # Modal for managing custom quotes
    ├── Settings/           # Settings tab logic and definitions
    ├── Types/              # TypeScript interfaces and enums
    ├── Utils/              # General utilities (Observable, capitalization)
    └── Views/              # Obsidian View definitions (ReactView)
```

---

## 4. Setup & Development

### Prerequisites
-   Node.js
-   npm

### Installation
1.  Clone the repository.
2.  Run `npm install` to install dependencies.

### Building
-   **Development**: `npm run dev`
    -   Starts `esbuild` in watch mode.
    -   Enables **Hot Module Replacement (HMR)**-like behavior via `EventSource` in `main.ts` (reloads Obsidian when files change).
-   **Production**: `npm run build`
    -   Minifies code, removes sourcemaps, and prepares `dist/` folder.

### Debugging
The `main.ts` file contains logic to emulate mobile environments on desktop for testing:
```typescript
if (process.env.NODE_ENV === "development") {
    if (process.env.EMULATE_MOBILE && !this.app.isMobile) {
        this.app.emulateMobile(true);
    }
    // ...
}
```
To use this, run: `npm run dev:mobile`.

---

## 5. Deep Dive: Core Logic

### `main.ts` - The Controller
-   **`onload()`**:
    -   Loads settings.
    -   Instantiates the `Observable` with loaded settings.
    -   Registers the `ReactView`.
    -   Adds the Settings Tab.
    -   **Critical**: Registers a `layout-change` event listener. This listener checks if the most recent leaf is "empty" and, if so, sets its view state to `BEAUTITAB_REACT_VIEW`. This is how the plugin "hijacks" new tabs.
-   **`versionCheck()`**: Compares local version against `package.json` on GitHub to notify users of updates (Beta or Stable).
-   **`openSwitcherCommand()`**: Executes a command from another plugin (e.g., `switcher:open`). It checks `app.plugins` and `app.internalPlugins` to ensure the target plugin is enabled before execution.

### `src/Views/ReactView.tsx` - The Bridge
-   **`onOpen()`**:
    -   Creates a React Root using `createRoot` (React 18).
    -   Wraps the `ReactApp` in `ObsidianContext.Provider` to pass the `app` instance down.
    -   Passes the `settingsObservable` to the app.
-   **`onClose()`**: Unmounts the React root to prevent memory leaks.

### `src/Utils/Observable.ts` - The Glue
-   A simple class with `setValue`, `getValue`, and `onChange`.
-   **Why?**: React components need to re-render when settings change. Passing the `Observable` allows components to subscribe to changes without forcing a full plugin reload or complex context updates from outside React.

### `src/Settings/Settings.ts` - Configuration
-   Defines `BeautitabPluginSettings` interface and `DEFAULT_SETTINGS`.
-   **`BeautitabPluginSettingTab`**: Uses standard Obsidian `Setting` API to build the configuration UI.
-   **Notable**: Handles image uploads (converting to Base64) and lists available search providers.

---

## 6. Deep Dive: UI & Features

### Backgrounds (`React/Utils/getBackground.ts`)
-   **Logic**:
    -   **Seasons & Holidays**: Uses `getSeasonalTag.ts` to determine the current date's "theme" (e.g., Halloween, Christmas, May 4th for Star Wars).
    -   **Unsplash**: Constructs a URL `https://source.unsplash.com/random?...` with tags.
    -   **Local**: Selects a random Base64 string from `settings.localBackgrounds`.
-   **Easter Egg**: `getEasterDate.ts` calculates the date of Easter for dynamic seasonal backgrounds.

### Time & Greeting
-   **`getTime.ts`**: Formats time based on 12h/24h setting.
-   **`getTimeOfDayGreeting.ts`**: Returns "Good morning/afternoon/evening" based on system hour.
-   **App.tsx**: Uses `setInterval` (1000ms) to update the time state locally.

### Bookmarks (`React/Utils/getBookmarks.ts`)
-   **Implementation**: Directly accesses Obsidian's internal bookmark plugin instance (`app.internalPlugins.plugins.bookmarks.instance`).
-   **Recursion**: Uses `flattenBookmarks` to traverse the bookmark tree (groups/items) and return a flat list or a specific group's items.

### Search Provider (`src/ChooseSearchProvider`)
-   **Discovery**: Iterates over `app.commands.commands` to find commands matching known search plugin IDs (e.g., `omnisearch`, `switcher`).
-   **Selection**: Allows the user to map the "Search" button to any of these commands.

---

## 7. Codebase Analysis (Synergies & Friction)

### Synergies
-   **Observable Pattern**: The use of `Observable.ts` is a highlight. It effectively decouples the Settings UI (imperative) from the React View (reactive). This ensures that toggling a setting (like "Show Time") instantly reflects in the UI without a reload.
-   **Component Isolation**: UI logic is well-separated from business logic. Complex date calculations (Easter, Seasonal tags) are in pure utility functions, making them easy to test and maintain.

### Friction Points & Technical Debt
1.  **Private API Usage**:
    -   *Issue*: The plugin accesses `app.internalPlugins` and `app.commands`, which are not part of the official public API.
    -   *Risk*: Future Obsidian updates could rename these properties, breaking the Bookmarks and Search features.
    -   *Remedy*: Use `app.workspace.getLeavesOfType` or other public methods where possible, or strictly type the internal interfaces to catch breaking changes early.
2.  **Base64 Image Storage**:
    -   *Issue*: Local background images are converted to Base64 strings and stored directly in `data.json`.
    -   *Impact*: Large images can bloat the settings file to megabytes, potentially slowing down load times and syncing.
    -   *Remedy*: Save images as binary files in a hidden folder (e.g., `.obsidian/plugins/beautitab/assets/`) and store only the file path in `data.json`.
3.  **Hardcoded Search Providers**:
    -   *Issue*: `SEARCH_PROVIDER` in `Settings.ts` is a hardcoded list of string IDs.
    -   *Impact*: Users cannot use a search plugin that isn't explicitly supported by the developer.
    -   *Remedy*: Allow users to input a custom Command ID text string in the settings if their provider isn't listed.
4.  **Unsplash Dependency**:
    -   *Issue*: Reliance on `source.unsplash.com` (which has been deprecated/changed) for random backgrounds.
    -   *Remedy*: Integrate with the Unsplash API directly using an API key or switch to a more stable placeholder service.

---

## 8. Credits & Screenshots

-   **Images**: Pulled from [Unsplash](http://www.unsplash.com).
-   **Quotes**: Pulled from the [Quotable API](https://github.com/lukePeavey/quotable).
-   **Inspiration**: Inspired by the Chrome extension [Momentum](https://momentumdash.com/).

![A screenshot showing the beautitab screen](screenshots/mountains.png)

### Gallery

| | |
|:-------------------------:|:-------------------------:|
| ![Screenshot](screenshots/screenshot1.png) | ![Screenshot](screenshots/screenshot2.png) |
| ![Screenshot](screenshots/screenshot3.png) | ![Screenshot](screenshots/screenshot4.png) |
| ![Screenshot](screenshots/screenshot5.png) | ![Screenshot](screenshots/screenshot6.png) |
| ![Screenshot](screenshots/screenshot8.png) | ![Screenshot](screenshots/screenshot9.png) |

![Settings screen](screenshots/settings.png)

# Leave a Tip

<a href="https://www.buymeacoffee.com/andrewmcgivery" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>
