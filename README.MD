# User Guide: jsPlay Pro

Welcome to **jsPlay Pro**, the ultimate offline-first code playground designed for maximum creative flow. This guide covers everything from basic setup to advanced visual editing and time-travel debugging.

---

## 🚀 Getting Started

1.  **Framework Selection**: Use the dropdown in the top-left corner to choose between **React, Vue, Angular, or Vanilla JS**. Choosing a framework will load a production-ready template.
2.  **Editing Code**: Write your code in the Monaco Editor. You'll get full IntelliSense and syntax highlighting tailored to your chosen framework.
3.  **Running the App**: Click the **"Run app"** button (or press `Ctrl+Enter`) to bundle and execute your code in the live preview window.
4.  **Navigation**: Use the **Activity Bar** on the left to switch between the **Explorer**, **Project History**, and **Dependencies**.
5.  **Local Projects**: Click the **Folder** icon in the activity bar to open a folder from your computer. You can edit and save local files directly.
6.  **Direct Snapshots**: Click the **Snapshot** icon in the header to capture a manual checkpoint of your project's current state.

---

## 🎨 Premium: Bi-Directional Visual Editor
Transition seamlessly between pure code and a visual builder.

*   **Switching Modes**: Toggle between **Code** and **Visual** views using the tabs in the Preview header.
*   **Click-to-Insert**: Open the **Library** tab in the Visual Inspector and simply click a component to inject clean, framework-specific code (JSX/HTML) directly into your project.
*   **Style Inspector**: Select any element in the preview to open the floating inspector. Instantly tweak Tailwind classes for typography, layout, spacing, and colors using a point-and-click interface.
*   **Two-Way AI Sync**: Changes made in the Visual Editor are intelligently merged back into your source code using AI-powered logic, preserving your code structure and formatting.
*   **Draggable Interface**: The Inspector panel is fully draggable—grab the header to move it out of your way while you design.

---

## ⚡ Command Palette & Navigation
*   **Omni-Search (`Ctrl+K`)**: Press `Ctrl + K` (or `Cmd + K`) to open the beautiful, glassmorphic palette. Search for files, invoke editor actions, switch frameworks, or trigger AI features instantly.
*   **Categorized Results**: Results are grouped by type (Files, Actions, Settings) for a structured, search-first experience.
*   **Active View Glow**: The activity bar shows a subtle glow for the currently active panel, helping you stay oriented.

---

## 📦 Dependencies & NPM Explorer
Manage your project's ecosystem without leaving the app.

*   **Registry Search**: Go to the **Dependencies** panel and search the real-time NPM registry.
*   **Instant Install**: Use arrow keys to navigate the suggested results and press `Enter` to install libraries directly into your sandbox.
*   **Visual Management**: Manage your installed packages in a clean, interactive list with version tracking.

---

## 🕒 History & Time Travel Debugging
Never fear a breaking change again.

*   **Auto-Snapshots**: jsPlay Pro automatically captures state and DOM snapshots of your application as you work.
*   **Visual Evolution (Code Diffing)**: Enter "Compare Mode" to see side-by-side diffs between your current code and any historical snapshot.
*   **Instant Restore**: Click on any snapshot in the history timeline to "time travel" back to that exact version of your project, including its state and dependencies.

---

## 🌐 Debugging & API Mocking
*   **Logic Tab**: Monitor real-time **Console logs** and **Network requests** (Fetch/XHR) in the preview's integrated console.
*   **Live Mocking**: Create mock API endpoints with custom JSON responses and artificial delays to test loading states and error handling.
*   **Fatal Error Highlighting**: Get descriptive error messages and stack traces overlaid directly on the preview when your build breaks.

---

## 🛠 Supported Technologies
*   **Frameworks**:
    *   **React**: Native support for JSX, core hooks (`useState`, `useEffect`), and functional components.
    *   **Vue**: Write clean Single File Components (`.vue`).
    *   **Angular**: Rapidly prototype Angular components without the standard CLI boilerplate.
*   **Styling**:
    *   **TailwindCSS**: Processed automatically via Play CDN—just add classes.
    *   **SCSS**: Full support for nested styles and variables in `.scss` files.
*   **Drafts & Collections**: Save your experiments as drafts in the **Collections** gallery for future reference.

---

## 🎹 Essential Keyboard Shortcuts
*   `Ctrl + Enter`: Run the application.
*   `Ctrl + K`: Open Command Palette / Omni-Search.
*   `Ctrl + S`: Save project / Download snapshot.
*   `Ctrl + /`: Toggle Sidebar visibility.
*   `Ctrl + Space`: Trigger IntelliSense (Monaco Editor).
*   `Esc`: Close modals or context menus.

---
*Created with Awe in jsPlay Pro.*
