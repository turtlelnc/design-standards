# Human Interface Guidelines — Supplementary Information for Other Systems

**Platform-adaptation guidance for Windows 10, Windows 11, Linux (personal computer), Linux (server), Windows Server, and Android**

| | |
|---|---|
| **Document** | Human-Interface-Guidelines-Supplementary-Information-for-Other-Systems |
| **Version** | 1.0 |
| **Date** | 6 December 2026 |
| **Status** | Supplementary design guidance. Not an Apple publication. |
| **Primary reference** | [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) |
| **Applies to** | Windows 10 (personal PC), Windows 11 (personal PC), Linux desktop, Linux server, Windows Server, Android |

> **About authority and scope.** Apple's Human Interface Guidelines (HIG) define the design language for Apple platforms. This document does not revise, extend, or speak for Apple. It translates the HIG's enduring principles into guidance for other operating systems, using each platform's official documentation as the authority for platform-specific behavior. When this document and an official platform document disagree, the platform document wins. When an Apple-specific rule (for example, a 44 pt touch target or an iOS navigation bar) conflicts with a platform's native convention, the native convention wins for that platform.

---

## Contents

1. [About this guide](#about-this-guide)
2. [Principles that travel across platforms](#1-principles-that-travel-across-platforms)
3. [Windows 10 (personal PC)](#2-windows-10-personal-pc)
4. [Windows 11 (personal PC)](#3-windows-11-personal-pc)
5. [Linux (personal PC)](#4-linux-personal-pc)
6. [Linux (server)](#5-linux-server)
7. [Windows Server](#6-windows-server)
8. [Android](#7-android)
9. [Cross-platform delivery](#8-cross-platform-delivery)
10. [Appendices](#appendix-a-apple-hig-principles-translated)
11. [Official source index](#appendix-d-official-source-index)

---

## About this guide

### Why this document exists

The HIG is intentionally platform-specific. It teaches designers to use the conventions of iOS, iPadOS, macOS, tvOS, visionOS, and watchOS so that apps feel inevitable on those devices. That same discipline — **native conventions, clear hierarchy, user control, accessibility, privacy, and craft** — is exactly what makes a product feel at home on Windows, Linux, or Android. Porting an Apple interface pixel-for-pixel does not produce a native experience; it produces a foreign one.

**Scope at a glance:** Windows 10 (personal PC), Windows 11 (personal PC), Linux (personal PC), Linux (server), Windows Server (server), and Android.

This guide is for teams that:

- ship the same product on Apple and non-Apple platforms;
- need a shared design vocabulary without flattening platform differences;
- are designing desktop apps, cross-platform utilities, developer tools, or server administration experiences;
- must satisfy accessibility, privacy, and security expectations on regulated or enterprise environments.

### How to use it

1. **Read the universal principles first.** They are the HIG ideas that survive translation.
2. **Read the platform section before drawing screens.** Each section states the platform's character, conventions, controls, input model, typography, materials, accessibility requirements, and failure modes.
3. **Use the checklists at the end of each section during design review and QA.**
4. **Prefer the platform's own components.** A native control is usually more accessible, more familiar, and cheaper to maintain than a replica.
5. **Treat the official source list as part of the specification.** Platform guidance changes; verify against current documentation for the OS versions you support.

### Conformance language

- **Must** — required for accessibility, security, legal compliance, or platform certification.
- **Should** — strong recommendation; deviate only with a documented reason and user testing.
- **Consider** — an option that may improve the experience in the right context.

### What this document is not

- It is not a claim that Apple endorses Windows, Linux, or Android design.
- It is not a substitute for the official HIG when designing for Apple platforms.
- It is not a component library or a pixel specification. It is a decision framework.
- It is not a guarantee of app-store approval. Google Play, Microsoft Store, and distribution policies change independently.

---

## 1. Principles that travel across platforms

### 1.1 The HIG's eight design principles, translated

Apple's current HIG describes eight principles: **Purpose, Agency, Responsibility, Familiarity, Flexibility, Simplicity, Craft, and Delight** ([Apple HIG — Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)). They are not Apple-specific; they are tests any interface can fail.

| HIG principle | What it asks | Cross-platform translation |
|---|---|---|
| **Purpose** | Make something meaningful; focus on what matters most. | Every screen needs one clear job. On desktop, do not fill a window because space is available. On a server, do not add a UI step that automation can remove. |
| **Agency** | Let people act in their own way and recover from mistakes. | Preserve platform undo/redo, keyboard shortcuts, back navigation, and escape routes. Prefer reversible actions to confirmation dialogs. |
| **Responsibility** | Consider the impact of the product on people and society. | Accessibility, privacy, security, honest status, safe defaults, and least privilege are part of the interface — not a compliance layer added later. |
| **Familiarity** | Use patterns people already know. | Use the platform's navigation, controls, terminology, and input conventions. A Windows app should feel like Windows; an Android app should feel like Android. |
| **Flexibility** | Adapt to different people, contexts, and abilities. | Support window resizing, display scaling, keyboard-only use, touch, screen readers, high contrast, reduced motion, dark/light themes, and localization. |
| **Simplicity** | Remove what does not serve the task. | Progressive disclosure; one primary action per view; sensible defaults; avoid duplicate controls for the same job. |
| **Craft** | Care about the details and the quality of the result. | Correct alignment, typography, focus states, loading behavior, empty states, error recovery, performance, and platform-consistent motion. |
| **Delight** | Create thoughtful moments, not decoration. | A well-timed animation, a clear success state, or a considerate empty state — always subordinate to clarity and speed. |

### 1.2 Platform convention is a usability feature

Users build a mental model from the operating system they use every day. Violating that model costs more than a novel visual style gains.

- **Windows users** expect a title bar, window controls, a command bar or menu, keyboard accelerators, right-click context menus, and system light/dark/accent settings.
- **Linux desktop users** expect their chosen desktop environment's window controls, header bars or menu bars, keyboard shortcuts, system theme, icon theme, and file chooser.
- **Android users** expect the system back gesture/button, a navigation bar or rail, Material components, notification channels, permission prompts, and app-specific back behavior.
- **Server administrators** expect a terminal, text configuration, predictable exit codes, logs, man pages, and automation-friendly commands — not consumer onboarding flows.

**Rule of thumb:** *If a platform has a standard control for the job, use it. If it does not, design the smallest custom control that follows the platform's visual and interaction grammar.*

### 1.3 Five adaptation rules

1. **Keep the information architecture; change the presentation.** A task flow can be shared. The navigation container, control chrome, and input handling should be native.
2. **Design for the weakest input and the smallest window.** If it works with a keyboard and a narrow window, it usually works with a mouse and a wide window. The reverse is not true.
3. **Do not ship a single skin.** Colors, corner radii, typography, elevation, and motion are platform grammar. Use design tokens with platform overrides.
4. **Make accessibility and privacy default states.** Focus order, accessible names, contrast, scaling, reduced motion, permission minimization, and safe defaults are design inputs, not release hardening.
5. **Test on the real platform.** Emulators and remote sessions are useful, but input latency, font rendering, high contrast, screen readers, and window management must be tested on the target OS.

### 1.4 Cross-platform baseline

These are starting points, not universal law. Verify against current platform documentation.

| Concern | Apple HIG baseline | Windows 10/11 | Linux desktop | Android | Server environments |
|---|---|---|---|---|---|
| Primary input | Touch, pointer, keyboard, remote, eyes | Mouse/keyboard first; touch, pen, gamepad | Mouse/keyboard; touch on some devices | Touch first; keyboard/pointer/stylus | Keyboard/CLI; remote GUI optional |
| Minimum touch target | 44 × 44 pt | 7.5 mm / 40 × 40 epx | Large enough for low-precision pointer; platform-dependent | 48 × 48 dp | Not applicable; CLI target is the command/flag |
| System typeface | SF Pro / SF Pro Rounded / New York | Segoe UI (Win10); Segoe UI Variable (Win11) | Adwaita Sans / Noto Sans / distribution default | Roboto / Google Sans (Material) | Terminal monospace; documentation body font |
| Theme | Light/dark, accent, increased contrast | Light/dark, accent, high contrast, transparency | Light/dark, accent, high contrast | Light/dark, dynamic color, contrast levels | High contrast, monochrome-safe output |
| Primary navigation | Tab bar, sidebar, navigation stack | NavigationView, CommandBar, menu | Header bar, view switcher, sidebar, menu | Navigation bar, navigation rail, drawer | Subcommands, flags, man pages |
| Modal pattern | Sheet, alert, popover | ContentDialog, Flyout | AdwAlertDialog, GtkDialog, KDialog | Dialog, bottom sheet | Confirmation/dry-run flags, not modal UI |
| Notifications | Notification Center, banners | Toast, Action Center | freedesktop notifications | Notification channels | journald/syslog/event log, alerts |
| Icons | SF Symbols | Segoe Fluent Icons (Win11); Segoe MDL2 Assets (Win10) | Symbolic icon theme | Material Symbols | Text/Unicode only when necessary |
| Settings | In-app settings + Settings app | In-app + Windows Settings | GSettings/dconf + app settings | In-app + Android Settings | Config files + CLI + policy |
| Files | Document picker, security-scoped URLs | FileOpenPicker/FileSavePicker, known folders | XDG portals, file chooser | Storage Access Framework | Filesystem hierarchy + permissions |

### 1.5 Anti-patterns that fail on every platform

- **iOS patterns pasted onto Android or Windows** — bottom tab bars on Android, iOS-style switches on Windows, action sheets on desktop.
- **Custom title bars and window chrome** that break snapping, accessibility, high contrast, or window controls.
- **Hover-only affordances** that make touch and keyboard use impossible.
- **Fixed layouts** that assume one window size or orientation.
- **Confirmation dialogs as the default safety net** when undo is possible.
- **Hard-coded colors, fonts, or corner radii** that ignore user theme, accent, contrast, or scaling.
- **Consumer onboarding in a server tool**; and, conversely, **raw error dumps in a consumer app**.
- **Permission prompts without context**, or broad permissions requested before they are needed.
- **Motion that cannot be reduced** or that delays the user's task.

---

## 2. Windows 10 (personal PC)

### 2.1 Platform snapshot

Windows 10 introduced the Universal Windows Platform (UWP) and, in 2017, the **Fluent Design System**. Microsoft describes Fluent around **five building blocks: light, depth, motion, material, and scale** ([Microsoft Learn — Acrylic material](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)). Windows 10 apps can be UWP, Win32, or hybrid; the design language is shared across them.

Windows 10 reached the end of general support on **14 October 2025** ([Microsoft Lifecycle — Windows 10 Home and Pro](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro)). Many organizations remain on Extended Security Updates (ESU). Treat Windows 10 as a **compatibility and enterprise target**, not a greenfield platform. New products should lead with Windows 11 and degrade gracefully on Windows 10.

**Platform character:** personal computer, windowed and multitasking, mouse-and-keyboard first, with touch, pen, and gamepad as first-class alternatives. Users personalize theme, accent color, transparency, and high contrast. The shell — Start, taskbar, Action Center, File Explorer, Settings — sets expectations for navigation and commands.

### 2.2 Design principles for Windows 10 apps

**Best practices**

- **Light and depth establish hierarchy.** Use contrast, layering, and elevation to show what is interactive and what is in front. Do not use shadows as decoration.
- **Motion explains change.** Use short, purposeful transitions to show where content came from and where it went. Respect the system animation setting.
- **Material creates context, not spectacle.** Acrylic belongs on transient or supporting surfaces; it should help users keep their place, not compete with content.
- **Scale across devices and windows.** Design for resizable windows, small tablets, large monitors, and different DPI. Do not assume a phone-sized canvas.
- **Respect personalization.** Use the user's theme, accent color, transparency preference, and high-contrast setting. Do not override them with a brand skin.
- **Be familiar.** Use Windows navigation, commands, keyboard conventions, and window behavior. Novelty should live in the content and the brand, not in basic controls.

### 2.3 Layout and navigation

**Use a recognizable app silhouette.** Microsoft's guidance describes common silhouettes built from a navigation area, a command area, and a content area ([Microsoft Learn — App silhouettes](https://learn.microsoft.com/en-us/windows/apps/design/basics/app-silhouette)). Choose one and keep it stable.

- **Left navigation** — a `NavigationView` pane for 5–10 top-level destinations; good for productivity apps and deep hierarchies.
- **Top navigation** — a horizontal `NavigationView` for a small number of peers; good for media, dashboards, and content browsers.
- **Command bar** — primary and secondary commands in a `CommandBar`, with overflow for the rest ([Microsoft Learn — Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar)).
- **Menu bar** — for document-centric apps with familiar File/Edit/View menus; pair with a command bar when appropriate.

**Navigation principles** ([Microsoft Learn — Navigation design basics](https://learn.microsoft.com/en-us/windows/apps/design/basics/navigation-basics)):

- **Consistency** — put navigation where Windows users expect it; use standard icons and labels.
- **Simplicity** — fewer destinations, clearer choices; hide what is not needed.
- **Clarity** — label destinations; show current location; provide a way back.
- **Flat vs. hierarchical** — use a flat structure for fewer than about eight clearly distinct peers; use hierarchy for ordered or parent-child content. Beyond two levels, provide a breadcrumb.
- **Avoid pogo-sticking** — do not force users up and down a hierarchy to move between related content.
- **Back behavior** — provide a visible back button when the app has a navigation stack; support keyboard and mouse back buttons; do not trap users.

**Window behavior**

- Set a sensible minimum window size; test at 320–400 epx width and at large desktop sizes.
- Support resize, maximize, snap, and multi-monitor DPI changes.
- Do not assume a fixed orientation. On tablets and 2-in-1s, support both landscape and portrait.
- Keep critical commands reachable in narrow windows; collapse secondary actions into overflow rather than clipping.

### 2.4 Typography

Windows 10 uses **Segoe UI** as the system UI typeface. (Windows 11 moved to Segoe UI Variable; see the next section.) Microsoft's type guidance applies to both ([Microsoft Learn — Typography in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/typography)).

**Best practices**

- Use one UI typeface; default to Segoe UI. Do not mix display fonts into controls.
- Use the Windows type ramp for hierarchy. Representative sizes: 12/16, 14/20, 18/24, 20/28, 28/36, 40/52, 68/92 epx.
- Use **sentence case** for labels, titles, buttons, and menu items. Avoid all caps and title case for UI text.
- Left-align body text; center only short text beneath icons or in empty states.
- Use ellipses for truncation; avoid clipping text. Provide a tooltip or accessible full text when truncation is unavoidable.
- Respect text scaling and DPI. Do not hard-code pixel sizes that break at 200% scaling.
- Minimum practical sizes: 12 epx regular / 14 epx semibold for UI text; smaller text is illegible in many languages.
- For non-Latin languages, use the platform's recommended font fallback; do not force Segoe UI onto scripts it does not cover.

### 2.5 Color and materials

**Color** ([Microsoft Learn — Color in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/color)):

- Support **light and dark** themes. Default to the user's system preference.
- Use **accent color** sparingly for interactive elements and state; generate accessible variants for both themes.
- Use color to indicate hierarchy and interactivity, not as the only carrier of meaning.
- Check contrast in both themes, at different ambient light levels, and for color-vision deficiencies. About 8% of men and 0.5% of women have red-green color-vision deficiency; do not rely on red/green alone.
- Respect high-contrast mode. Do not hard-code colors that block theme resource lookup.

**Materials** ([Microsoft Learn — Acrylic material](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)):

- **Background acrylic** — for transient surfaces that should stay visually related to the desktop: context menus, flyouts, light-dismiss panes.
- **In-app acrylic** — for supporting UI that overlaps content, such as navigation panes in compact modes.
- Do not use acrylic on large background surfaces or layer multiple acrylic panes edge-to-edge.
- Do not place accent-colored text or hyperlinks on acrylic; contrast is unreliable.
- Acrylic is GPU-intensive and is automatically disabled in Battery Saver, when transparency is off, on low-end hardware, and in high contrast. Design the solid fallback; never depend on translucency for meaning.

### 2.6 Controls and commands

- Use standard WinUI/UWP controls before building custom ones. Native controls carry keyboard behavior, UI Automation, high-contrast support, and theme resources.
- **CommandBar**: primary commands visible, secondary commands in overflow. Place it where Windows users expect it: top for large screens, bottom for small handhelds and touch-keyboard scenarios. Use `AppBarButton`, `AppBarToggleButton`, and separators. Prefer `CommandBar` over legacy `AppBar` for new Windows 10 apps.
- **NavigationView**: supports left/top modes, a settings item, pane footer, and adaptive behavior. Use it instead of a hand-built hamburger.
- **ContentDialog** for blocking choices that require a response; **Flyout** for lightweight contextual UI; **MenuFlyout** for commands.
- **ToggleSwitch** for immediate on/off settings; **CheckBox** for independent selections; **RadioButton** for mutually exclusive options.
- **ProgressRing/ProgressBar** for determinate and indeterminate waits; keep the UI responsive and explain long operations.
- **Live Tiles** and **toast notifications** are Windows 10 shell surfaces. Use them for glanceable status and timely actions, not as the only way to access critical information. Respect Action Center and quiet hours.

### 2.7 Input

Windows 10 supports mouse, keyboard, touch, pen, and gamepad. Design for all of them, even if one is primary.

**Mouse and keyboard**

- Provide hover, pressed, focused, and disabled states.
- Right-click opens a context menu for the object under the pointer; do not overload right-click with unrelated global actions.
- Every action must be reachable by keyboard. Maintain a logical tab order and visible focus.
- Support standard accelerators (Ctrl+C/V/X/Z, Ctrl+S, F1/Help) and access keys (Alt+letter) where appropriate.
- Hover must never be the only way to discover an action.

**Touch and pen**

- Minimum touch target: **7.5 mm square, approximately 40 × 40 epx** at 135 PPI and 1.0× scaling ([Microsoft Learn — Guidelines for touch targets](https://learn.microsoft.com/en-us/windows/apps/design/input/guidelines-for-targeting)).
- Increase targets for frequent or destructive actions; add padding around small icons.
- Support touch scrolling, pinch-zoom where content supports it, and pen ink where the app is creative.
- Avoid double-click, right-click, and chording as the only path to an action; provide single-tap and keyboard equivalents.
- Do not rely on precise hover for tooltips on touch; provide a visible label or an explicit info affordance.

**Gamepad and accessibility devices**

- Ensure focus is always visible and reachable with a D-pad; support A/B/Back conventions where the app is gamepad-enabled.
- Test with Narrator, Magnifier, high contrast, and on-screen keyboard.

### 2.8 Accessibility

Microsoft's accessibility guidance is comprehensive ([Microsoft Learn — Accessibility overview](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-overview)). Minimum expectations:

- **UI Automation** — expose role, name, state, value, and actions for every control. Use automation peers for custom controls.
- **Screen readers** — Narrator and third-party screen readers must be able to read the UI in a logical order.
- **Keyboard** — every action reachable; visible focus; no keyboard traps.
- **High contrast** — respect system colors; do not hard-code colors that defeat high-contrast themes.
- **Text scaling and DPI** — layout must survive 200% text and display scaling.
- **Media** — captions and alternative audio for meaningful audio/video.
- **Accessible names** — short, descriptive, unique; avoid redundant "button" suffixes.
- **Alternative UI** — provide a simplified mode when animation, transparency, or complex visuals interfere with access.

### 2.9 Notifications, settings, files, privacy, and performance

- **Notifications** — toast content should be specific and actionable; deep-link to the relevant item; respect user quiet hours and notification settings; do not use notifications for promotion without consent.
- **Settings** — put app-specific settings in the app; use Windows Settings for system-level permissions and defaults. Label settings with the user's vocabulary, not internal feature names.
- **Files** — use `FileOpenPicker`/`FileSavePicker` and known folders; preserve recent files; handle long paths, OneDrive placeholders, and network locations gracefully.
- **Privacy** — request capabilities only when needed; explain why; provide a clear privacy policy; do not collect identifiers silently.
- **Performance** — acrylic and animations cost GPU/battery; keep startup fast; virtualize long lists; avoid blocking the UI thread; show progress for operations over a few hundred milliseconds.

### 2.10 Windows 10 design checklist

- [ ] App uses a recognizable Windows silhouette and native navigation.
- [ ] Window resizes from narrow to wide without clipping; minimum size is sane.
- [ ] All commands are reachable by keyboard; focus is visible; tab order is logical.
- [ ] Touch targets are at least 7.5 mm / 40 × 40 epx; destructive targets are larger or separated.
- [ ] Light/dark, accent, high contrast, and transparency-off states are designed.
- [ ] Acrylic is used only where appropriate and has a solid fallback.
- [ ] Typography uses Segoe UI, sentence case, and the Windows type ramp; text scales.
- [ ] UI Automation names/roles are present; Narrator reads the app sensibly.
- [ ] Toast and Live Tile behavior is optional, actionable, and privacy-safe.
- [ ] File pickers, known folders, and recent files behave correctly.
- [ ] The app remains usable on Windows 11 and on touch-only devices.

### 2.11 Official sources for Windows 10

- [Design principles (Windows 11, current Fluent guidance)](https://learn.microsoft.com/en-us/windows/apps/design/design-principles)
- [Design guidelines overview](https://learn.microsoft.com/en-us/windows/apps/design/guidelines-overview)
- [Design Windows apps (UWP design hub)](https://learn.microsoft.com/en-us/windows/uwp/design/)
- [Navigation design basics](https://learn.microsoft.com/en-us/windows/apps/design/basics/navigation-basics)
- [NavigationView](https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview)
- [Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar)
- [App silhouettes](https://learn.microsoft.com/en-us/windows/apps/design/basics/app-silhouette)
- [Typography in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/typography)
- [Color in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/color)
- [Acrylic material](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)
- [Segoe MDL2 Assets icons](https://learn.microsoft.com/en-us/windows/apps/design/iconography/segoe-ui-symbol-font)
- [Guidelines for touch targets](https://learn.microsoft.com/en-us/windows/apps/design/input/guidelines-for-targeting)
- [Accessibility overview](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-overview)
- [What's new in Windows 10, build 17763 (Fluent controls)](https://learn.microsoft.com/en-us/windows/uwp/whats-new/windows-10-build-17763)
- [Windows 10 Home and Pro lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro)

---

## 3. Windows 11 (personal PC)

### 3.1 Platform snapshot

Windows 11 is Microsoft's current personal-computer platform and the primary target for new Windows apps. It evolves Fluent into a softer, calmer visual language while preserving Windows conventions. The recommended native stack for new Windows apps is **WinUI 3 / Windows App SDK**; Win32 and .NET apps can adopt the same visual system.

Microsoft defines five design principles for Windows 11 ([Microsoft Learn — Windows 11 design principles](https://learn.microsoft.com/en-us/windows/apps/design/design-principles)):

- **Effortless** — faster and more intuitive; focus and precision.
- **Calm** — softer and decluttered; fades into the background.
- **Personal** — adapts to individual needs and preferences.
- **Familiar** — a refreshed look with no learning curve.
- **Complete + Coherent** — a visually seamless experience across platforms.

The **signature experiences** that express this language are color, elevation and layering, iconography, materials, shapes and geometry, typography, and motion.

### 3.2 Design principles in practice

**Best practices**

- **Calm is an interaction goal, not a color palette.** Reduce chrome, competing accents, and unnecessary motion. Let content carry the hierarchy.
- **Use Mica to connect the window to the desktop, not to decorate content.** It belongs to the window backdrop and title bar, behind content.
- **Use layering to explain structure.** Base, commanding, and content layers should be visually distinct but quiet.
- **Keep the Windows grammar.** Title bar, window controls, navigation, command bars, keyboard accelerators, and system settings remain familiar.
- **Personalize without surrendering legibility.** Respect theme, accent, transparency, contrast, and animation preferences.
- **Make focus obvious.** Active/inactive window states, focus rectangles, and selection states must survive Mica, Acrylic, and dark mode.

### 3.3 Layout, geometry, and navigation

**App silhouette.** Use the same navigation/command/content model as Windows 10, with Windows 11 proportions and materials. `NavigationView` supports Left, Top, and LeftCompact modes; use it for top-level destinations. Pair it with `CommandBar`, `MenuBar`, or `TabView` as appropriate.

**Geometry** ([Microsoft Learn — Geometry in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry)):

- **8 px** corner radius for top-level containers: app windows, flyouts, dialogs.
- **4 px** corner radius for in-page controls: buttons, check boxes, combo boxes, text boxes, list backplates, bars, sliders, scroll bars.
- **0 px** where straight edges meet, where elements touch (for example, the two halves of a split button), where a flyout connects to its invoker, and for maximized/snapped window corners.
- Use consistent gutters and nested spacing; avoid rounding every element independently.
- Do not round a control that visually connects to another surface; the seam should disappear.

**Navigation and windows**

- Keep the title bar recognizable; if you customize it, preserve drag, double-click-to-maximize, system menu, caption buttons, and high-contrast behavior.
- Show Mica in the title bar by extending content into the non-client area with a transparent custom title bar.
- Support **Snap layouts** and window snapping; test at snapped widths. Do not assume a wide canvas.
- Support multiple windows and tabs where the task benefits; do not force everything into one window.
- Preserve back navigation, breadcrumbs for deep hierarchies, and clear current-location indicators.
- Place Settings in the NavigationView footer or a clearly labeled location; use a gear icon consistently.

### 3.4 Typography

Windows 11 uses **Segoe UI Variable**, a variable font with weight and optical-size axes ([Microsoft Learn — Typography in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/typography)).

- **Weights:** Light 300, Semilight 350, Regular 400, Semibold 600, Bold 700. Use Regular for body, Semibold for titles.
- **Optical size:** automatic; prioritizes legibility at small sizes and personality at display sizes (8–36 pt).
- **Minimums:** 14 px Semibold and 12 px Regular; smaller text is illegible in some languages.
- **Casing:** sentence case for all UI text, including titles.
- **Alignment:** left by default; center only for short text under icons.
- **Truncation:** ellipses in most cases; clipping only in rare cases.
- **Type ramp:** use the WinUI type styles rather than ad-hoc sizes: 12/16, 14/20, 18/24, 20/28, 28/36, 40/52, 68/92 epx.
- **Localization:** use the platform font fallback for non-Latin scripts; do not force Segoe UI Variable onto scripts it does not cover.
- **Scaling:** text scales automatically in XAML; design in effective pixels and test at 200%.

### 3.5 Color and materials

**Color** ([Microsoft Learn — Color in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/color)):

- Light and dark themes are first-class; default to the system preference.
- Accent color is for emphasis and interactive state, not large surfaces.
- Color indicates hierarchy and interactivity; never use color alone to convey status.
- Check contrast in both themes and high contrast; consider ambient light and color-vision deficiency.
- Use theme resources and brushes; do not hard-code hex values.

**Materials** ([Microsoft Learn — Materials in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/materials)):

- **Mica** — opaque, wallpaper-tinted backdrop for long-lived windows. It has active/inactive states, improving focus. Use it as the base layer, with a content layer above.
- **Mica Alt** — stronger wallpaper tint; for tabbed title bars and cases needing more contrast between title bar and commanding areas.
- **Acrylic** — now reserved for transient, light-dismiss surfaces such as flyouts and context menus; brighter and more translucent than Windows 10.
- **Smoke** — translucent black dimming behind modal UI; not mode-aware.
- **Layering** — base (Mica/Mica Alt), commanding layer where needed, content layer. Apply the material once; do not apply a backdrop to an element.
- **Fallbacks** — Mica/Acrylic fall back to solid colors in high contrast, transparency-off, Battery Saver, low-end hardware, and older Windows versions. Design the fallback.
- **Legibility** — do not put accent-colored text or hyperlinks on Acrylic; maintain contrast ratios.

**Icons** ([Microsoft Learn — Icons in Windows apps](https://learn.microsoft.com/en-us/windows/apps/design/style/icons)):

- Use **Segoe Fluent Icons** on Windows 11; Segoe MDL2 Assets remains for Windows 10 compatibility.
- Use icons for actions and navigation where the meaning is clear at small sizes; pair with labels when ambiguity is possible.
- Keep stroke weight, corner geometry, and metaphor consistent with the Fluent set.
- Provide a fallback for Windows 10: the newer glyphs may not exist in Segoe MDL2 Assets.

### 3.6 Controls and commands

- Use WinUI 3 controls: `NavigationView`, `CommandBar`, `MenuBar`, `TabView`, `InfoBar`, `ContentDialog`, `Flyout`, `TeachingTip`, `Expander`, `SettingsCard`, `ItemsRepeater`.
- Prefer standard controls over custom templates; native controls carry focus, automation, high contrast, and theme behavior.
- **CommandBar** for commands; **MenuBar** for document menus; **TabView** for multiple documents/workspaces.
- **ContentDialog** for blocking decisions; **Flyout** for light contextual tasks; **TeachingTip** for first-run education, used sparingly.
- **InfoBar** for inline status and non-blocking warnings; do not use a dialog for every message.
- **Widgets** are glanceable, limited-interaction surfaces. Do not move essential workflows into a widget.
- Keep command placement stable across window sizes; move secondary actions into overflow rather than hiding primary ones.

### 3.7 Input and accessibility

- Mouse, keyboard, touch, pen, and gamepad all remain first-class.
- Touch target: **7.5 mm / 40 × 40 epx** minimum; larger for frequent/destructive actions.
- Keyboard: every action reachable; logical tab order; visible focus; standard accelerators; access keys.
- Narrator/UI Automation: accessible names, roles, states, and custom control peers.
- High contrast, text scaling, reduced motion, and transparency-off states must be tested.
- **Reduced motion:** honor the system setting; replace large transitions with fades or instant changes.
- **Focus:** visible focus must survive Mica, Acrylic, dark mode, and high contrast.

### 3.8 Notifications, settings, files, privacy, and performance

- Toasts should be timely, specific, and actionable; respect Focus Assist/quiet hours and notification settings.
- Settings should be discoverable and labeled in user terms; use system settings for OS-level permissions.
- Use file pickers and known folders; support cloud placeholders and long paths.
- Request only the capabilities you need; explain sensitive access; minimize telemetry.
- Mica/Acrylic and animations have power/performance costs; test on battery and low-end hardware; keep startup and resizing responsive.

### 3.9 Windows 10 compatibility

- Do not require Windows 11-only features. Detect Mica, rounded corners, Segoe UI Variable, Segoe Fluent Icons, and newer controls at runtime.
- Provide solid-color fallbacks and Windows 10-compatible icon glyphs.
- Test the same build on Windows 10 and Windows 11; window chrome, fonts, and materials differ.
- Keep the information architecture and command model stable across both; visual differences should be token-level, not structural.

### 3.10 Windows 11 design checklist

- [ ] The app follows the Windows 11 principles: effortless, calm, personal, familiar, coherent.
- [ ] Mica/Mica Alt is applied to the window backdrop, not to content; fallbacks are designed.
- [ ] Corner radii follow 8 px / 4 px / 0 px rules; touching elements are not rounded.
- [ ] Segoe UI Variable and the type ramp are used; sentence case; text scales.
- [ ] NavigationView/CommandBar/TabView are used appropriately; title bar remains functional.
- [ ] Snap layouts, narrow windows, and multi-monitor DPI are tested.
- [ ] Light/dark, accent, high contrast, transparency-off, and reduced-motion states are designed.
- [ ] Segoe Fluent Icons are used with a Windows 10 fallback where needed.
- [ ] Narrator, keyboard-only use, and touch targets pass.
- [ ] Windows 10 compatibility is verified.

### 3.11 Official sources for Windows 11

- [Windows 11 design principles](https://learn.microsoft.com/en-us/windows/apps/design/design-principles)
- [Design guidelines overview](https://learn.microsoft.com/en-us/windows/apps/design/guidelines-overview)
- [Geometry in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry)
- [Materials in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/materials)
- [Mica material](https://learn.microsoft.com/en-us/windows/apps/design/style/mica)
- [Acrylic material](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)
- [Typography in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/typography)
- [Color in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/color)
- [Icons in Windows apps](https://learn.microsoft.com/en-us/windows/apps/design/style/icons)
- [NavigationView](https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview)
- [Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar)
- [Navigation design basics](https://learn.microsoft.com/en-us/windows/apps/design/basics/navigation-basics)
- [Accessibility overview](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-overview)
- [Guidelines for touch targets](https://learn.microsoft.com/en-us/windows/apps/design/input/guidelines-for-targeting)

---

## 4. Linux (personal PC)

### 4.1 Platform snapshot

There is no single "Linux desktop." GNOME, KDE Plasma, Xfce, Cinnamon, MATE, and others have distinct conventions, and distributions customize them further. Applications may use GTK, Qt, Electron, or custom toolkits; display servers may be X11 or Wayland; packaging may be distribution packages, Flatpak, or Snap.

This diversity is the platform's defining constraint. A Linux app must choose its target environment(s), follow the relevant desktop HIG, and use freedesktop.org standards for interoperability.

**Primary references**

- **GNOME Human Interface Guidelines** — the HIG for GNOME/GTK/libadwaita apps ([GNOME HIG](https://developer.gnome.org/hig/)).
- **KDE Human Interface Guidelines** — the HIG for KDE Plasma/Qt/Kirigami apps ([KDE HIG](https://develop.kde.org/hig/)).
- **freedesktop.org specifications** — cross-desktop standards for desktop entries, icons, notifications, base directories, and portals ([freedesktop.org specifications](https://specifications.freedesktop.org/)).

### 4.2 Design principles

**GNOME** defines four principles ([GNOME HIG — Design Principles](https://developer.gnome.org/hig/principles.html)):

- **Design for People** — inclusive across abilities, cultures, and form factors; little specialist knowledge required.
- **Make it Simple** — the best apps do one thing well; progressive disclosure; frequent actions close at hand.
- **Reduce User Effort** — automate where possible; minimize steps; reduce memory burden; keep text short.
- **Be Considerate** — anticipate and prevent mistakes; prefer undo to confirmation; respect time and attention.

**KDE** frames its philosophy as **"Simple by default, powerful when needed"** ([KDE HIG](https://develop.kde.org/hig/)). KDE apps should be welcoming to new users while exposing depth for power users, and should integrate with Plasma while remaining functional elsewhere.

**Cross-desktop rules**

- Use the target desktop's native widgets and patterns. A GTK app that imitates Qt, or a Qt app that imitates GNOME, will feel wrong in both.
- Respect the system font, icon theme, color scheme, dark/light preference, accent color, and high-contrast setting.
- Use freedesktop standards for anything that crosses applications: desktop entries, MIME types, icons, notifications, file choosers, and sandboxed file access.
- Do not require a specific desktop environment unless the app is explicitly a component of it.
- Test on at least one GTK-based and one Qt-based desktop if you claim cross-desktop support.

### 4.3 Layout, windows, and navigation

**GNOME / libadwaita**

- **Header bars** are the standard window chrome: primary actions at the start (left in LTR), title or view switcher in the center, menu at the end. Keep controls few; leave blank space for dragging; give every primary control a tooltip ([GNOME HIG — Header Bars](https://developer.gnome.org/hig/patterns/containers/header-bars.html)).
- Prefer borderless header-bar buttons for icon-only, icon-and-label, and split buttons. Avoid label-only, suggested/destructive, and linked buttons in the header bar.
- Use **view switchers** for a small number of peer views; use a **sidebar** for many destinations; use **tabs** only when the content model is document-like.
- Use **AdwAlertDialog** for alerts and action dialogs. Put Cancel before the affirmative action; make the affirmative label a specific verb ("Save", "Print", not "OK"); support Esc for cancel and Return for the affirmative action when safe ([GNOME HIG — Dialogs](https://developer.gnome.org/hig/patterns/feedback/dialogs.html)).
- Never pop up a dialog unexpectedly; dialogs should be modal to a parent and receive initial focus.

**KDE Plasma**

- Respect the user's chosen window decoration, menu bar, toolbar, and shortcut configuration. Do not hard-code a single layout that ignores Plasma settings.
- Use Kirigami/QQC2 controls for Plasma-native apps; use standard actions, shortcuts, and KIO for file access.
- Keep the "simple by default, powerful when needed" split: expose common actions immediately; put advanced options behind a clearly labeled menu, panel, or settings page.
- Follow Plasma's conventions for window controls, toolbars, and context menus; do not import GNOME header-bar patterns into a Plasma app.

**Window management**

- Support resizing, tiling, snapping, multiple workspaces, and multi-monitor setups.
- Decide between client-side decorations (CSD) and server-side decorations (SSD) deliberately; do not draw fake window controls.
- Set a sensible minimum size; test at narrow widths and at high DPI.
- Preserve keyboard window management (Alt+Tab, Super+arrows, etc.) and do not grab reserved system shortcuts.

### 4.4 Typography and color

**Typography** ([GNOME HIG — Typography](https://developer.gnome.org/hig/guidelines/typography.html))

- Use the system font. GNOME's default is Adwaita Sans (an Inter variant); KDE and distributions may use Noto Sans, Inter, or another system font.
- Use the desktop's standard text styles rather than hard-coded sizes. GNOME exposes body, heading, caption, title, and title 1–4 styles.
- Minimize the number of sizes and weights. Use weight and color for hierarchy, not many font families.
- Avoid italics/oblique for UI text; avoid all caps.
- Do not hard-code font sizes; use relative values so accessibility scaling works.
- Do not place text over busy textures or images; contrast is fragile.

**Color and theme**

- Use system colors and symbolic icons; support light, dark, and high-contrast variants.
- Respect the user's accent color where the toolkit exposes it; do not override the system theme with a fixed brand palette.
- Check contrast for text and controls; never use color alone to convey state.
- Test with the desktop's high-contrast theme and large-text setting.

### 4.5 Controls and input

**Controls**

- Use GTK 4/libadwaita for GNOME apps; Qt 6/Kirigami for Plasma apps. Use native dialogs, popovers, toasts, and notifications.
- Prefer standard controls over custom drawing; native controls provide accessibility, keyboard behavior, and theme integration.
- Use a **popover** for lightweight contextual UI, a **dialog** for blocking decisions, and a **toast** for non-critical feedback.
- Use the **file chooser portal** and **desktop portals** for sandboxed apps; do not assume direct filesystem access.

**Keyboard** ([GNOME HIG — Keyboard](https://developer.gnome.org/hig/guidelines/keyboard.html))

- Every action must be reachable by keyboard.
- Use standard shortcuts (Ctrl+C/V/X/Z/S, Ctrl+F, etc.) and mnemonic access keys (Alt+letter) where labels exist.
- Do not use the Super key for app shortcuts; it is reserved for system shortcuts.
- Keep focus order logical; labels should precede their controls; provide visible focus.
- Test with keyboard-only use.

**Pointer and touch** ([GNOME HIG — Pointer & Touch](https://developer.gnome.org/hig/guidelines/pointer-touch.html))

- Support mouse, touchpad, touchscreen, trackball, and graphics tablet; do not reference a specific device in UI text ("move the mouse").
- Primary action activates/selects; secondary action opens a context menu. Do not use the secondary action for destructive alternatives.
- Do not rely on hover to reveal essential actions or information.
- Avoid double-click and chording as the only path; provide single-click and keyboard alternatives.
- Make click targets large enough for low-precision pointer use; support scroll, pan, and zoom conventions.

### 4.6 Accessibility

GNOME's accessibility guidance ([GNOME HIG — Accessibility](https://developer.gnome.org/hig/guidelines/accessibility.html)) applies broadly:

- Every element has a short, descriptive accessible name.
- Test with **Orca** (screen reader), **high contrast**, **large text**, **keyboard-only**, and the **on-screen keyboard**.
- Expose roles, states, and actions through AT-SPI; use native widgets where possible.
- Provide alternatives to audio/video (captions, transcripts).
- Respect reduced motion and animation settings.
- Ensure focus is visible and never trapped.

### 4.7 Desktop integration, sandboxing, and security

- **XDG Base Directory** — store configuration in `$XDG_CONFIG_HOME`, data in `$XDG_DATA_HOME`, cache in `$XDG_CACHE_HOME`, state in `$XDG_STATE_HOME` ([XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)).
- **Desktop entries** — provide a valid `.desktop` file with `Name`, `Exec`, `Icon`, `Categories`, `MimeType`, and `StartupWMClass` ([Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)).
- **Icons** — install icons in the icon theme hierarchy and follow the icon naming specification; provide symbolic variants for panel/toolbar use.
- **Notifications** — use the freedesktop notification specification; set urgency appropriately; support actions; do not spam ([Desktop Notifications Specification](https://specifications.freedesktop.org/notification-spec/latest/)).
- **Portals** — use XDG Desktop Portals for file choosers, screenshots, screen casting, notifications, and other privileged operations; this is required for Flatpak and recommended for Snap.
- **Sandboxing** — Flatpak/Snap apps must declare minimal permissions; request filesystem/network/device access only when needed; explain permission requests.
- **Secrets** — use libsecret/Secret Service; never store credentials in world-readable config files.
- **Updates** — integrate with the distribution or packaging system; do not silently self-update in ways that bypass the package manager.

### 4.8 Linux desktop design checklist

- [ ] Target desktop environment(s) are explicit; the correct HIG is followed.
- [ ] Native toolkit and controls are used; custom chrome is minimal.
- [ ] Header bar/menu bar, window controls, and shortcuts match the desktop.
- [ ] System font, icon theme, light/dark, accent, and high contrast are respected.
- [ ] Keyboard-only use, Orca, large text, and on-screen keyboard are tested.
- [ ] XDG directories, desktop entry, icon names, and MIME types are correct.
- [ ] Notifications use the freedesktop spec and are not abused.
- [ ] File access uses portals; sandbox permissions are minimal and explained.
- [ ] The app works on at least one GTK and one Qt desktop if cross-desktop support is claimed.
- [ ] Tiling, workspaces, multi-monitor, and high DPI are tested.

### 4.9 Official sources for Linux desktop

- [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
- [GNOME HIG — Design Principles](https://developer.gnome.org/hig/principles.html)
- [GNOME HIG — Typography](https://developer.gnome.org/hig/guidelines/typography.html)
- [GNOME HIG — Keyboard](https://developer.gnome.org/hig/guidelines/keyboard.html)
- [GNOME HIG — Pointer & Touch](https://developer.gnome.org/hig/guidelines/pointer-touch.html)
- [GNOME HIG — Accessibility](https://developer.gnome.org/hig/guidelines/accessibility.html)
- [GNOME HIG — Header Bars](https://developer.gnome.org/hig/patterns/containers/header-bars.html)
- [GNOME HIG — Dialogs](https://developer.gnome.org/hig/patterns/feedback/dialogs.html)
- [GNOME HIG — Notifications](https://developer.gnome.org/hig/patterns/feedback/notifications.html)
- [KDE Human Interface Guidelines](https://develop.kde.org/hig/)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)
- [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
- [Desktop Notifications Specification](https://specifications.freedesktop.org/notification-spec/latest/)
- [freedesktop.org specifications](https://specifications.freedesktop.org/)

---

## 5. Linux (server)

### 5.1 Platform snapshot

A Linux server is usually **headless**: there is no local graphical UI, administration happens over SSH or a remote console, and the system runs unattended for long periods. The "interface" is the command line, configuration files, logs, service state, and automation. Distributions differ, but the Linux kernel, systemd, the filesystem hierarchy, and POSIX conventions provide a shared grammar.

Design guidance for servers is therefore **operations design**, not visual design. It still follows the HIG's principles: clarity, familiarity, user control, responsibility, simplicity, craft, and respect for the operator's time.

### 5.2 Design principles for server software

- **Predictable and idempotent** — running the same command twice should not produce a worse state. Configuration management must converge.
- **Explicit and non-interactive** — commands should work without a TTY; prompts should be opt-in. Automation cannot answer questions.
- **Least privilege** — run as a dedicated user; drop capabilities; isolate with namespaces, cgroups, SELinux/AppArmor, and systemd sandboxing.
- **Secure by default** — deny by default, require explicit opt-in for risky behavior, never ship default passwords or world-readable secrets.
- **Observable** — emit structured logs, meaningful exit codes, metrics, and health signals. Silent failure is a design defect.
- **Composable** — accept stdin, write stdout, report diagnostics to stderr, and cooperate with pipelines.
- **Documented** — a man page, `--help`, examples, and a changelog are part of the interface.
- **Compatible** — respect the filesystem hierarchy, POSIX conventions, distribution packaging, and long-term upgrade paths.

### 5.3 Filesystem and configuration

The Linux filesystem hierarchy is a shared contract ([hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html)):

| Path | Purpose | Design rule |
|---|---|---|
| `/etc` | Host-specific configuration | Put configuration here; keep it text-based, versionable, and readable. |
| `/var` | Variable data: logs, spools, caches, service state | Put mutable state here; do not write state into `/usr`. |
| `/usr` | Read-only user utilities and applications | Treat as immutable; never write runtime state here. |
| `/run` | Runtime state since boot | Recreate on boot; do not persist critical data. |
| `/srv` | Site-specific served data | Use for data served by the system, not for application code. |
| `/opt` | Add-on packages | Use for self-contained third-party software when the distribution allows. |
| `/home` | User home directories | Respect user ownership and XDG directories. |
| `/tmp` | Temporary files | Assume it can be cleared; use `PrivateTmp` for services where appropriate. |

**Configuration rules**

- Prefer plain text with a documented schema; validate before applying.
- Support drop-in directories (for example, `*.conf.d`) so packages and administrators can override without editing vendor files.
- Define precedence clearly: defaults < vendor config < local config < environment/CLI.
- Preserve unknown keys and comments when rewriting configuration where feasible.
- Never store secrets in world-readable files; use permissions, a secret manager, or systemd credentials.
- Document reload vs. restart semantics; validate configuration before reload.
- Use `tmpfiles.d` for runtime directories and `sysusers.d` for system users, rather than ad-hoc shell scripts.

### 5.4 Service design with systemd

systemd is the default service manager on most mainstream distributions ([systemd](https://systemd.io/); [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)).

**Unit design**

- Use the correct service `Type`: `simple` (default), `notify` (sd_notify readiness), `forking` (legacy daemons), `oneshot` (setup tasks), `exec` (readiness after exec).
- Set `ExecStart` to an absolute path; avoid shell wrappers unless required.
- Define `Restart=` and `RestartSec=` deliberately; avoid restart storms.
- Use `User=`/`Group=` or `DynamicUser=yes`; never run network services as root without a documented reason.
- Declare dependencies (`After=`, `Wants=`, `Requires=`) accurately; do not create ordering cycles.
- Use socket activation for on-demand services and to avoid binding privileged ports as root.
- Use timers for scheduled work instead of cron where the distribution is systemd-based.
- Use `RuntimeDirectory=`, `StateDirectory=`, `CacheDirectory=`, `LogsDirectory=` for managed writable paths.

**Hardening** ([systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html))

Start from a restrictive profile and relax only what the service needs:

```ini
[Service]
DynamicUser=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
RestrictNamespaces=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
CapabilityBoundingSet=
ReadWritePaths=/var/lib/my-service
```

- `DynamicUser=yes` implies `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome=read-only`, and private temporary directories; use it for services that do not need a stable UID.
- `SystemCallFilter=@system-service` is a starting point; test the service's actual syscalls before tightening further.
- `ProtectSystem=strict` makes most of the filesystem read-only; allow specific writable paths with `ReadWritePaths=`.
- Do not use `ProtectSystem=strict` and then grant broad write access; that defeats the purpose.
- Test hardening with the service's real workload, not just startup.

### 5.5 Command-line interface design

The CLI is the product's primary UI. Treat it with the same care as a screen.

**Discoverability and help**

- Provide `--help` and a man page. The man page should cover synopsis, description, options, files, environment, exit status, examples, and see-also.
- Use consistent option names: long options (`--verbose`), short options (`-v`), and `--` to end option parsing.
- Use standard verbs and nouns; avoid inventing a private vocabulary when a POSIX/GNU convention exists.
- Document defaults and precedence.

**Behavior**

- Be non-interactive by default. Prompt only when stdin/stdout are a TTY and the operation is destructive or ambiguous; provide `--yes`/`--force` for automation and `--dry-run`/`--what-if` where possible.
- Be idempotent. A second run should not duplicate resources or fail unnecessarily.
- Read data from stdin, write data to stdout, and write diagnostics/progress to stderr. This makes pipelines work.
- Disable color and interactive progress when not a TTY; honor `NO_COLOR` and `TERM=dumb`.
- Use exit codes consistently: `0` success, non-zero failure; use distinct codes for usage errors where documented. Do not print a stack trace by default.
- Handle signals gracefully: `SIGTERM` should stop accepting work, finish or checkpoint safely, and exit promptly. `SIGINT` should cancel cleanly.
- Use timeouts for network and child processes; do not hang forever.
- Emit machine-readable output (`--json`, `--porcelain`) when the result is consumed by other tools.
- Localize human messages, but keep stable machine-readable keys in English.

**Errors**

- Say what failed, why, and what to do next.
- Include the relevant path, unit, host, or identifier.
- Do not leak secrets in error messages or logs.
- Separate user error (usage, invalid config) from system error (permission, network, disk).

### 5.6 Logging and observability

- Use **journald** for service logs ([journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)); stdout/stderr from systemd units is captured automatically.
- Use structured fields (`--unit`, `PRIORITY`, custom fields) so logs can be filtered and aggregated.
- Log at appropriate priorities; do not log routine success at error level, and do not hide failures at debug level.
- Avoid logging secrets, tokens, passwords, or full request bodies with personal data.
- Consider rate limiting and log rotation; journald has built-in rate limits and persistence settings.
- For distributed systems, include a correlation/request ID; export logs to the organization's aggregation system when appropriate.
- Expose health/readiness endpoints and metrics; document what "healthy" means.
- Audit security-relevant events (authentication, privilege changes, configuration changes) separately from application logs.

### 5.7 Security and operations

- Run services as dedicated users; use `DynamicUser` where a stable UID is not required.
- Use SELinux or AppArmor profiles where the distribution provides them; do not disable them to make an app work.
- Bind only the ports you need; use a firewall; prefer Unix sockets or localhost for internal services.
- Use TLS for network communication; validate certificates; do not disable verification by default.
- Verify package signatures and use the distribution's update mechanism; provide security advisories.
- Protect secrets with file permissions, systemd credentials, or a secret manager; never commit them to configuration.
- Support backup/restore and documented disaster recovery.
- Provide an uninstall path that removes services, users, and runtime files without deleting user data unexpectedly.
- Document resource requirements (CPU, memory, disk, ports, kernel features) and failure modes.

### 5.8 Packaging and compatibility

- Follow the distribution's packaging guidelines; install binaries under `/usr`, configuration under `/etc`, state under `/var`, units under `/usr/lib/systemd/system` or the distro's path.
- Use `tmpfiles.d` and `sysusers.d` for runtime directories and service accounts.
- Provide a man page, license, changelog, and upgrade notes.
- Preserve administrator modifications to configuration on upgrade; use `.rpmnew`/`.dpkg-dist` conventions or drop-ins.
- Avoid depending on a specific init system if you claim portability; if you require systemd, state it.
- Test upgrades from the previous supported release; test offline/air-gapped installs if relevant.
- Respect POSIX and GNU conventions where applicable; document Linux-specific extensions.

### 5.9 Linux server design checklist

- [ ] The service runs as a non-root user, with a minimal capability set.
- [ ] systemd hardening directives are applied and tested.
- [ ] Configuration lives in `/etc`, state in `/var`, runtime data in `/run`; `/usr` is read-only.
- [ ] CLI is non-interactive by default; `--help`, man page, `--dry-run`/`--json` exist where useful.
- [ ] Exit codes, stdout/stderr, and signal handling are documented and tested.
- [ ] Logs are structured, rate-limited, secret-free, and available via journalctl.
- [ ] Health checks, metrics, and audit events are defined.
- [ ] SELinux/AppArmor, firewall, TLS, and least privilege are addressed.
- [ ] Packaging, upgrade, and uninstall paths are tested.
- [ ] The service behaves correctly on the supported distributions and init/systemd versions.

### 5.10 Official sources for Linux server

- [hier(7) — filesystem hierarchy](https://man7.org/linux/man-pages/man7/hier.7.html)
- [systemd — System and Service Manager](https://systemd.io/)
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd.exec — execution environment and sandboxing](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)
- [Linux man-pages](https://man7.org/linux/man-pages/)
- [GNU Coding Standards](https://www.gnu.org/prep/standards/standards.html)
- [posixoptions(7)](https://man7.org/linux/man-pages/man7/posixoptions.7.html)

---

## 6. Windows Server

### 6.1 Platform snapshot

Windows Server is an infrastructure platform: domain services, file and storage, networking, virtualization, remote desktop, web services, and line-of-business workloads. It can run with a **Desktop Experience** (full GUI) or **Server Core** (no local GUI), and it is increasingly managed remotely through **Windows Admin Center (WAC)**, **RSAT**, **PowerShell**, **Windows Admin Center**, and Azure Arc.

The design audience is not a consumer; it is an administrator operating under change control, compliance, and uptime constraints. The HIG principles still apply, but the "interface" is often a management console, a PowerShell module, a web admin portal, or a configuration policy.

### 6.2 Design principles for server experiences

- **Secure by default** — least privilege, least functionality, explicit opt-in for risky features, and no default credentials.
- **Remote-first** — assume the server is headless or behind a jump host; do not require local GUI interaction.
- **Explicit scope** — always show which server, cluster, site, or tenant an action will affect. Ambiguous scope is a safety defect.
- **Safe operations** — support `-WhatIf`, `-Confirm`, dry-run, previews, and undo where possible. Destructive actions require clear confirmation and audit.
- **Automation-friendly** — every GUI action should have a PowerShell/CLI equivalent; output should be objects or machine-readable, not formatted text.
- **Observable** — status, events, logs, and audit trails are part of the UI. Do not hide failures behind a green checkmark.
- **Consistent with Windows administration** — use familiar Windows conventions, terminology, and controls; do not import consumer or mobile patterns.
- **Accessible and inclusive** — keyboard-first, screen-reader-compatible, high contrast, scalable text, localized.

### 6.3 Installation and UI modes

- **Server Core** has no local GUI. Administration must work through PowerShell, command-line tools, remote MMC/RSAT, WAC, WinRM, or OpenSSH ([Microsoft Learn — Administer a Server Core server](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-administer)).
- **Desktop Experience** adds the familiar Windows shell and GUI tools, but it is optional and increases the attack surface. Do not require it for routine administration.
- If you provide a GUI, follow the Windows 10/11 design guidance for layout, typography, input, high contrast, and accessibility. Keep information density high and decorative chrome low.
- Prefer **remote management** over local logon. Design for disconnected, intermittent, and low-bandwidth links.
- Do not assume a single server; design for clusters, fleets, and multi-tenant environments.

### 6.4 Management console and portal design

**Server Manager / MMC-style consoles**

- Provide a clear scope header (server/cluster/site) and a refresh/status indicator.
- Group tasks by the administrator's goal, not by internal service architecture.
- Use standard Windows controls: property sheets, list views, tree views, wizards, and task dialogs.
- Show progress for long-running operations; allow cancel where safe; log the result.
- Make destructive actions visually distinct; require confirmation with the object name and scope.
- Preserve column widths, sort order, and filter state per administrator where the tool supports it.
- Provide keyboard navigation, accelerators, and accessible names.

**Windows Admin Center (WAC)**

WAC is a browser-based management product for physical, virtual, on-premises, Azure, and hosted Windows Server infrastructure ([Microsoft Learn — Windows Admin Center overview](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)).

- Make the connection/scope explicit at all times; switching servers must be obvious and safe.
- Organize tools by administrator tasks: overview, events, certificates, devices, networking, registry, roles and features, storage, updates.
- Use role-based access and least privilege; do not expose destructive tools to read-only users.
- Show gateway/connection health and credential expiry; fail closed with actionable errors.
- Provide audit/logging for administrative actions.
- Design for keyboard and screen-reader use; browser zoom and high contrast must work.
- Do not overload the dashboard with decorative cards; prioritize health, alerts, and next actions.

### 6.5 PowerShell and command-line UX

PowerShell is a first-class administrative interface. Treat its design as seriously as a GUI.

- **Verb-Noun** naming with approved verbs (`Get-`, `Set-`, `New-`, `Remove-`, `Start-`, `Stop-`, `Test-`). Avoid ambiguous verbs.
- **Parameters** should be named, typed, and discoverable via tab completion and `Get-Help`. Provide sensible defaults; make destructive parameters explicit.
- **`ShouldProcess`** for state-changing commands, enabling `-WhatIf` and `-Confirm`.
- **Pipeline** input/output: accept objects from the pipeline; emit objects, not formatted strings. Use `Write-Verbose`, `Write-Warning`, `Write-Error`, and `Write-Progress` appropriately.
- **Errors**: use terminating/non-terminating errors deliberately; include the target object and remediation; do not swallow exceptions.
- **Output**: return structured objects with stable properties; use formatting files for human-readable views; support `-AsJob`/background jobs for long operations where appropriate.
- **Idempotency**: running a command twice should not create duplicates or fail unnecessarily.
- **Help**: comment-based help with synopsis, description, parameters, examples, inputs, outputs, notes, and links.
- **Compatibility**: avoid breaking parameter names/properties across versions; use versioned modules and deprecation warnings.

### 6.6 Security, compliance, and identity

- Start from **Microsoft security baselines** and the organization's policy; document deviations ([Microsoft Learn — Windows security baselines](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines)).
- Use **secured-core** features where supported; protect credentials with Credential Guard/LSA protections; use LAPS for local administrator passwords.
- Enable firewall, TLS, signing, and audit policy; centralize events; protect log integrity.
- Use **least privilege** and **Just Enough Administration (JEA)** for delegated administration; use role-based access in WAC and System Center.
- Use **WDAC/AppLocker** to control code; use **BitLocker** for data at rest where appropriate.
- Keep systems patched; plan reboot windows; use Hotpatch where supported to reduce restarts.
- Back up system state and data; test restore, not just backup.
- Do not weaken security defaults to simplify a demo or onboarding flow.

### 6.7 Reliability, performance, and operations

- Model the server's roles and features explicitly; show dependencies and impact before changes.
- Provide health/status, performance counters, event logs, and capacity information.
- Make update/reboot behavior predictable; show affected roles and maintenance windows.
- Support clustering, failover, storage, and networking tasks with clear scope and preflight checks.
- Log administrative actions with who/what/when/where/result.
- Provide exportable reports and machine-readable output for change management.
- Design for delegated administration and multi-server fleets, not just a single box.

### 6.8 Accessibility and inclusion for admin tools

- Keyboard-first operation; visible focus; logical tab order; accelerators.
- Screen-reader-compatible controls and accessible names.
- High contrast and text scaling; do not rely on color alone for status.
- Support remote sessions with low bandwidth and high latency.
- Localize administrator-facing text; keep command/parameter names stable in English for scripts.
- Provide documentation in accessible formats (headings, tables, alt text, keyboard instructions).

### 6.9 Windows Server design checklist

- [ ] The experience works on Server Core without a local GUI.
- [ ] Scope (server/cluster/site/tenant) is always visible and confirmed for destructive actions.
- [ ] Every GUI action has a PowerShell/CLI equivalent where feasible.
- [ ] `-WhatIf`/`-Confirm`/dry-run and audit logging exist for state-changing operations.
- [ ] Security baselines, least privilege, firewall, TLS, and patching are addressed.
- [ ] Status, events, logs, and health are visible and actionable.
- [ ] Keyboard, screen reader, high contrast, and text scaling are tested.
- [ ] Remote/low-bandwidth operation is tested.
- [ ] Backup/restore, upgrade, and uninstall paths are documented.
- [ ] The tool works across supported Windows Server versions.

### 6.10 Official sources for Windows Server

- [Windows Server documentation](https://learn.microsoft.com/en-us/windows-server/)
- [Windows Server management documentation](https://learn.microsoft.com/en-us/windows-server/administration/)
- [Administer a Server Core server](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-administer)
- [Windows Admin Center overview](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)
- [Windows security baselines](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines)
- [What's new in Windows Server 2025](https://learn.microsoft.com/en-us/windows-server/get-started/whats-new-windows-server-2025)
- [PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [Windows Server management overview](https://learn.microsoft.com/en-us/windows-server/administration/)

---

## 7. Android

### 7.1 Platform snapshot

Android is a touch-first, highly varied platform: phones, tablets, foldables, ChromeOS devices, car displays, TVs, and XR. Material Design 3 (M3) is Google's open-source design system; **M3 Expressive** adds emotion-driven color, motion, adaptive components, flexible typography, and shape ([Material Design 3](https://m3.material.io/)). Android 15+ enforces **edge-to-edge** by default for apps targeting API 35 ([Android 15 behavior changes](https://developer.android.com/about/versions/15/behavior-changes-15)).

Android apps must work across OEM skins, window sizes, input modes, font scales, locales, and dark/light themes. Design for the platform, not for a single Pixel device.

### 7.2 Design principles

- **Personal** — dynamic color and user expression; support Material You theming.
- **Adaptive** — layouts respond to window size, posture, and input, not device category.
- **Expressive** — use color, shape, type, and motion to communicate hierarchy and emotion, without sacrificing clarity.
- **Accessible by default** — 48 dp touch targets, content descriptions, contrast, focus order, captions.
- **Platform-native** — Material components, Android navigation, system back, notification channels, permission model.
- **User control** — predictable back behavior, undo/snackbar, clear destructive actions, no surprise navigation.

### 7.3 Layout and adaptive design

Android's adaptive guidance uses **window size classes**: compact, medium, expanded (and larger breakpoints in Material 3) ([Android — Get started with adaptive apps](https://developer.android.com/develop/ui/compose/layouts/adaptive); [Material 3 — Layout](https://m3.material.io/foundations)).

- Design from the **app window**, not the physical device. Multi-window, desktop windowing, and foldable postures change the available size.
- Use canonical layouts: **list-detail**, **supporting pane**, **feed**; switch components rather than stretching a phone layout.
- On compact widths, show one pane and bottom navigation. On medium/expanded, show a navigation rail and/or two panes.
- Support **foldable postures** (tabletop, book) and hinge-aware layouts where relevant.
- Handle **edge-to-edge** and insets: status bar, navigation bar, gesture handle, display cutout, IME. Do not hide content under system bars.
- Test font scale, display size, dark theme, RTL, and multi-window.
- Avoid fixed orientations; if orientation is locked, document why and provide a good landscape/portrait experience.

### 7.4 Navigation

- **Bottom navigation bar** for 3–5 top-level destinations on compact screens.
- **Navigation rail** for medium/expanded screens; combine with a bottom bar only when the information architecture justifies it.
- **Navigation drawer** for many destinations or secondary navigation; do not use it for 3–5 primary destinations on phones.
- **Top app bar** for title, primary action, and overflow; use a large top app bar only when content supports it.
- **Predictive back** — support the system back gesture/button; do not intercept back in ways that surprise users; preserve the back stack and state.
- **Deep links** should open the right destination and back stack, not a dead-end screen.
- Avoid iOS-style tab bars, segmented controls, and action sheets; use Material equivalents.

### 7.5 Typography and color

**Typography** ([Material 3 — Typography](https://m3.material.io/styles/typography/overview))

- Use the Material type scale: display, headline, title, body, and label roles; M3 provides 15 baseline and 15 emphasized styles.
- Use **sp** for text sizes so font scaling works; never use fixed px for text.
- Use Material tokens for font, line height, size, tracking, and weight.
- Roboto is the canonical Android/Material typeface; Google Sans may be appropriate for branded/expressive contexts; use the platform's font fallback for other scripts.
- Maintain readable line length and contrast; test at 200% font scale.
- Avoid all caps for long text; use it only for short labels where the platform style calls for it.

**Color** ([Material 3 — Color](https://m3.material.io/styles/color/overview))

- Use Material color roles (primary, on-primary, primary-container, surface, surface-variant, outline, error, etc.) rather than raw hex values.
- Support **dynamic color** (user wallpaper/content-derived) and a **baseline** fallback; do not let brand color break contrast.
- Provide light and dark themes; support contrast levels.
- Do not use color alone to convey status; pair with icons, text, or shape.
- Check contrast: 4.5:1 for normal text, 3:1 for large text (Android accessibility guidance) ([Android — Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps)).

### 7.6 Components and patterns

- Use Material 3 components: buttons, FAB/extended FAB, top app bar, navigation bar/rail/drawer, bottom sheet, dialog, snackbar, text fields, cards, lists, chips, segmented buttons, progress indicators, toolbars, split buttons, button groups.
- Follow component anatomy and interaction guidance; do not restyle a Material component into an iOS control.
- **FAB** is for the single most important action on a screen; do not use multiple FABs or a FAB for navigation.
- **Snackbar** for lightweight feedback with an optional action; **dialog** for blocking decisions; **bottom sheet** for contextual tasks.
- **Touch targets** at least 48 × 48 dp, even if the visual icon is smaller ([Android accessibility](https://developer.android.com/guide/topics/ui/accessibility/apps)).
- Use **haptics** for meaningful confirmation, not every tap; respect system haptic settings.
- Use **motion physics** and Material transitions to explain hierarchy; support reduced motion.

### 7.7 Accessibility

- **TalkBack** and other screen readers: provide content descriptions, semantic roles, headings, state descriptions, and custom actions.
- **Focus order** must be logical; group related elements; do not trap focus.
- **Touch targets** 48 × 48 dp minimum; larger for frequent/destructive actions.
- **Contrast** 4.5:1 normal text, 3:1 large text; never use color alone.
- **Font scale** up to 200% and display size changes must not clip or overlap.
- **Captions/transcripts** for audio/video; avoid autoplay audio.
- **Switch Access**, **Voice Access**, and keyboard navigation must be tested.
- Use **Accessibility Scanner** and automated checks; test with a screen reader, not just lint.

### 7.8 Notifications, privacy, and security

- Use **notification channels** with clear names and importance; let users control them.
- Request `POST_NOTIFICATIONS` at a contextual moment, not on first launch; explain the value.
- Notifications should be timely, actionable, and deep-linked; do not use them for spam or unexplained promotion.
- Request permissions **in context** and only when needed; provide rationale; degrade gracefully if denied.
- Use **scoped storage** and the **Storage Access Framework**; do not request broad file access unnecessarily.
- Respect privacy indicators and data-safety declarations; minimize collection; be transparent.
- Follow Google Play policies for background location, sensitive permissions, ads, and data safety.

### 7.9 Devices, OEMs, and localization

- Test on multiple OEM skins and screen sizes; do not assume Pixel behavior.
- Respect system bars, gesture navigation, cutouts, and keyboard/IME insets.
- Support RTL layouts, locale-specific formats, and translated text expansion.
- Provide adaptive icons, splash screen, and dark theme.
- For Wear OS, TV, XR, and Auto, use the dedicated design guidance; do not stretch the phone UI.
- Consider Android Go/low-RAM devices if your market includes them; keep APK size and memory reasonable.

### 7.10 Android design checklist

- [ ] Layout uses window size classes and canonical adaptive layouts; no fixed phone-only layout.
- [ ] Edge-to-edge and insets are handled on Android 15+.
- [ ] Navigation uses bottom bar/rail/drawer appropriately; predictive back works.
- [ ] Material 3 components and color roles are used; dynamic color has a baseline fallback.
- [ ] Typography uses the Material type scale and sp; 200% font scale is tested.
- [ ] Touch targets are at least 48 × 48 dp; contrast meets 4.5:1 / 3:1.
- [ ] TalkBack, content descriptions, focus order, and custom actions are tested.
- [ ] Notification channels and permission requests are contextual.
- [ ] Storage uses SAF/scoped storage; permissions are minimal.
- [ ] RTL, dark theme, multi-window, foldables, and OEM variations are tested.

### 7.11 Official sources for Android

- [Material Design 3](https://m3.material.io/)
- [Material 3 — Typography](https://m3.material.io/styles/typography/overview)
- [Material 3 — Color](https://m3.material.io/styles/color/overview)
- [Material 3 — Layout](https://m3.material.io/foundations)
- [Material 3 — Accessibility](https://m3.material.io/foundations/accessible-design/overview)
- [Android Design & Plan](https://developer.android.com/design)
- [Android mobile design guides](https://developer.android.com/design/ui/mobile)
- [Get started with adaptive apps](https://developer.android.com/develop/ui/compose/layouts/adaptive)
- [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility)
- [Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps)
- [Android 15 behavior changes — edge-to-edge](https://developer.android.com/about/versions/15/behavior-changes-15)
- [Android navigation](https://developer.android.com/guide/navigation)

---

## 8. Cross-platform delivery

### 8.1 Design tokens with platform overrides

Do not ship one visual skin to every platform. Define semantic tokens and override them per platform:

| Token | Apple | Windows | Linux | Android |
|---|---|---|---|---|
| `color.accent` | System tint / brand | User accent / brand | System accent / brand | Material primary / dynamic color |
| `color.background` | System background | Theme background / Mica | System theme background | Surface / surface-container |
| `type.body` | SF Pro | Segoe UI / Segoe UI Variable | System font | Roboto / Material body |
| `radius.control` | Platform control radius | 4 px (Win11) | Toolkit theme | Material shape token |
| `motion.duration` | Platform defaults | Fluent motion | Toolkit/desktop defaults | Material motion tokens |
| `target.min` | 44 pt | 40 × 40 epx / 7.5 mm | Large pointer target | 48 × 48 dp |

Use platform-native components and only brand the surfaces that are safe to brand (content, illustration, accent). Do not brand the window controls, system navigation, or permission prompts.

### 8.2 Component mapping

| Need | Apple HIG | Windows | Linux desktop | Android |
|---|---|---|---|---|
| Primary navigation | Tab bar / sidebar | NavigationView | Header bar / sidebar / view switcher | Navigation bar / rail / drawer |
| Toolbar | Toolbar | CommandBar | Header bar / toolbar | Top app bar / toolbar |
| Modal choice | Alert / action sheet | ContentDialog | AdwAlertDialog / KDialog | Dialog / bottom sheet |
| Context menu | Context menu | MenuFlyout / ContextFlyout | Popover / context menu | Overflow / context menu |
| Notifications | Notification Center | Toast / Action Center | freedesktop notifications | Notification channels |
| Settings | Settings app + in-app | Windows Settings + in-app | GSettings/dconf + in-app | Android Settings + in-app |
| File access | Document picker | FileOpenPicker/FileSavePicker | XDG portal / file chooser | Storage Access Framework |
| Icons | SF Symbols | Segoe Fluent Icons / MDL2 | Symbolic icon theme | Material Symbols |
| Loading | Progress indicators | ProgressRing/Bar | Spinner/progress | Linear/circular progress |
| Undo | Undo/redo | Undo/redo | Undo/redo | Snackbar undo |

### 8.3 Accessibility matrix

Test every platform with:

- keyboard-only (where available);
- screen reader (Narrator, Orca, TalkBack);
- high contrast / increased contrast;
- 200% text/display scaling;
- reduced motion;
- dark and light themes;
- touch targets / pointer precision;
- RTL and a long-string locale;
- captions/transcripts for media;
- color-vision deficiency simulation.

### 8.4 QA matrix

| Dimension | Windows 10/11 | Linux desktop | Linux server | Windows Server | Android |
|---|---|---|---|---|---|
| Window sizes | Narrow, snapped, maximized, multi-monitor | Tiled, floating, multi-monitor | N/A | Remote console sizes | Compact, medium, expanded, multi-window |
| Input | Mouse, keyboard, touch, pen, gamepad | Mouse, keyboard, touch | SSH/console | RDP, keyboard, PowerShell | Touch, keyboard, stylus, switch |
| Theme | Light/dark, accent, high contrast | Light/dark, accent, high contrast | Terminal/ANSI, no color | High contrast/console | Light/dark, dynamic color |
| Locale | RTL, long strings | RTL, long strings | UTF-8, `LANG`/`LC_*` | RTL, long strings | RTL, long strings |
| Failure | Offline, permission denied, disk full | Offline, portal denied | Disk full, service failure, signal | Remote disconnect, policy denied | Permission denied, process death |

### 8.5 Anti-patterns, summarized

- Copying iOS navigation, switches, or action sheets onto Android/Windows/Linux.
- Building a custom window chrome that breaks OS window management.
- Hover-only actions, double-click-only actions, or no keyboard path.
- Fixed layouts that fail at narrow widths or 200% text.
- Hard-coded colors/fonts/radii that ignore user settings.
- Confirmation dialogs for everything; no undo.
- Consumer onboarding in server tools; raw stack traces in consumer apps.
- Requesting broad permissions before context; silent data collection.
- Server services running as root; interactive prompts in automation.
- Android apps that ignore insets, predictive back, or 48 dp targets.

### 8.6 Release checklist

- [ ] Platform-specific design review completed against this document and the official sources.
- [ ] Native controls used; custom controls documented and accessibility-tested.
- [ ] All input modalities tested; keyboard path exists on desktop.
- [ ] Themes, high contrast, scaling, reduced motion, and RTL verified.
- [ ] Screen readers tested on each platform.
- [ ] Privacy/permissions minimized and explained.
- [ ] Server tools: scope, dry-run, audit, least privilege, logs verified.
- [ ] Performance tested on low-end and battery-powered devices.
- [ ] Localization and long-string expansion verified.
- [ ] Platform lifecycle/support status considered (especially Windows 10).

### 8.7 Six-platform comparison

| Platform | Native UI stack | Signature visual language | Primary input | Distribution / lifecycle |
|---|---|---|---|---|
| **Windows 10 (personal PC)** | Win32, UWP, WinUI 2 | Fluent five blocks; Acrylic; Segoe UI; Segoe MDL2 Assets | Mouse/keyboard first; touch, pen, gamepad | MSIX/Win32/Store; general support ended 14 Oct 2025; ESU |
| **Windows 11 (personal PC)** | WinUI 3 / Windows App SDK, Win32 | Fluent evolution; Mica/Mica Alt, Acrylic, Smoke; 8/4 px geometry; Segoe UI Variable; Segoe Fluent Icons | Mouse/keyboard first; touch, pen, gamepad | MSIX/Win32/Store; current primary target |
| **Linux (personal PC)** | GTK 4 + libadwaita; Qt 6 + Kirigami; Electron | GNOME/KDE HIG; system theme, icons, fonts; symbolic icons | Mouse/keyboard; touch on supported devices | Distribution packages, Flatpak, Snap; distro lifecycle |
| **Linux (server)** | No GUI; systemd, POSIX CLI, config files, journald | Text output, exit codes, logs, man pages | SSH/console; automation | Distro repositories; long-term support releases |
| **Windows Server** | Server Core (no GUI), Desktop Experience, WAC, PowerShell, RSAT | Windows admin conventions; high information density; status/audit first | Remote PowerShell/RDP/WAC; keyboard | Windows Update/WSUS/Azure Arc; LTSC servicing |
| **Android** | Jetpack Compose/Views + Material 3 | M3 / M3 Expressive; dynamic color; Material type scale; shape/motion | Touch first; keyboard, stylus, switch access | Google Play/APK; API levels and OEM updates |

---

## Appendix A: Apple HIG principles translated

| Apple HIG principle | Windows | Linux desktop | Linux server | Windows Server | Android |
|---|---|---|---|---|---|
| Purpose | One clear job per window/view; calm hierarchy | One job per app/view; progressive disclosure | One job per command/service; no interactive noise | One job per console/tool; explicit scope | One primary action per screen; clear hierarchy |
| Agency | Back, undo, keyboard, window control | Undo, keyboard, portal permissions | Idempotent commands, dry-run, reversible changes | WhatIf/Confirm, delegated admin, undo where possible | Predictive back, undo snackbar, permission control |
| Responsibility | Privacy, accessibility, safe defaults | Sandbox permissions, accessibility, theme respect | Least privilege, secure defaults, secret handling | Baselines, least privilege, audit | Permissions, data safety, accessibility |
| Familiarity | Windows navigation/commands | Desktop HIG and toolkit conventions | POSIX/systemd/FHS conventions | Windows admin conventions/PowerShell | Material components/Android back |
| Flexibility | Resizable windows, input modes, themes | Tiling, themes, input devices, scaling | Distro/init/systemd compatibility, automation | Remote/headless/GUI modes, scale | Window size classes, foldables, input modes |
| Simplicity | Declutter, overflow commands | Header-bar restraint, one thing well | Minimal flags, clear defaults | Task-oriented tools, no decorative UI | Material hierarchy, one FAB |
| Craft | Focus states, Mica fallbacks, type ramp | Native widgets, contrast, focus | Exit codes, logs, man pages, tests | Preflight, audit, reliable errors | Insets, motion, 48 dp, TalkBack |
| Delight | Calm motion, Mica focus | Purposeful animation | Fast, predictable operations | Clear status and safe automation | Expressive motion/color, haptics |

## Appendix B: Platform-specific requirements and strong recommendations

**Windows 10/11**

- Must support keyboard access and visible focus.
- Must support light/dark and high contrast; must not hard-code colors that block theme resources.
- Should provide at least 7.5 mm / 40 × 40 epx touch targets; larger for frequent or destructive actions.
- Must provide accessible names/roles via UI Automation.
- Must not break window controls, snapping, or DPI scaling with custom chrome.

**Linux desktop**

- Must follow the target desktop's HIG and use native toolkit controls.
- Must respect system font, theme, icons, high contrast, and scaling.
- Must support keyboard navigation and accessible names (AT-SPI).
- Must use XDG portals for sandboxed file access.
- Must not grab reserved system shortcuts (Super).

**Linux server**

- Should run services as a dedicated non-root user with least privilege unless a documented requirement says otherwise.
- Must be non-interactive by default and automation-friendly.
- Must use FHS correctly (`/etc`, `/var`, `/usr`, `/run`).
- Must log securely and provide meaningful exit codes/signals.
- Must document configuration, upgrade, and uninstall.

**Windows Server**

- Should work on Server Core, or provide a documented remote/CLI path that does not require a local GUI.
- Must show scope and require confirmation for destructive actions.
- Must support `-WhatIf`/`-Confirm` and audit logging where applicable.
- Must follow security baselines and least privilege.
- Must be accessible via keyboard and screen reader.

**Android**

- Must handle edge-to-edge insets on Android 15+.
- Should provide at least 48 × 48 dp touch targets and descriptive accessibility labels.
- Must support predictive back and the Android back stack.
- Must use runtime permissions contextually and minimize data access.
- Must support font scaling, dark theme, and RTL.

## Appendix C: Glossary

- **Adaptive layout** — a layout that changes structure in response to window size, posture, or input.
- **Acrylic** — a translucent Fluent material for transient/supporting surfaces.
- **Mica** — an opaque, wallpaper-tinted Windows 11 backdrop material for long-lived windows.
- **Density** — the amount of information per unit area; desktop/server tools often need higher density than consumer mobile apps.
- **Edge-to-edge** — drawing under system bars and handling insets; enforced on Android 15+ for apps targeting API 35.
- **Fluent Design System** — Microsoft's design language built on light, depth, motion, material, and scale.
- **HIG** — Human Interface Guidelines.
- **Material 3 / M3 Expressive** — Google's current Android design system and its expressive evolution.
- **Mica Alt** — a stronger-tinted Mica variant for tabbed title bars and commanding layers.
- **Safe area / insets** — regions not covered by system UI, cutouts, or gesture areas.
- **Server Core** — a Windows Server installation option without the full desktop GUI.
- **Window size class** — Android/Material categorization of window width as compact, medium, expanded, etc.
- **XDG** — freedesktop.org cross-desktop specifications (base directories, desktop entries, portals, notifications).

## Appendix D: Official source index

### Apple HIG (baseline)

- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Design principles](https://developer.apple.com/design/human-interface-guidelines/design-principles)
- [Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [Layout](https://developer.apple.com/design/human-interface-guidelines/layout)
- [Color](https://developer.apple.com/design/human-interface-guidelines/color)
- [Typography](https://developer.apple.com/design/human-interface-guidelines/typography)
- [Motion](https://developer.apple.com/design/human-interface-guidelines/motion)
- [Privacy](https://developer.apple.com/design/human-interface-guidelines/privacy)
- [Settings](https://developer.apple.com/design/human-interface-guidelines/settings)
- [Notifications](https://developer.apple.com/design/human-interface-guidelines/managing-notifications)
- [Modality](https://developer.apple.com/design/human-interface-guidelines/modality)
- [Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars)
- [Toolbars](https://developer.apple.com/design/human-interface-guidelines/toolbars)
- [Sidebars](https://developer.apple.com/design/human-interface-guidelines/sidebars)
- [Alerts](https://developer.apple.com/design/human-interface-guidelines/alerts)
- [Action sheets](https://developer.apple.com/design/human-interface-guidelines/action-sheets)
- [Context menus](https://developer.apple.com/design/human-interface-guidelines/context-menus)
- [File management](https://developer.apple.com/design/human-interface-guidelines/file-management)
- [Onboarding](https://developer.apple.com/design/human-interface-guidelines/onboarding)
- [Loading](https://developer.apple.com/design/human-interface-guidelines/loading)
- [Feedback](https://developer.apple.com/design/human-interface-guidelines/feedback)
- [Inclusion](https://developer.apple.com/design/human-interface-guidelines/inclusion)
- [Writing](https://developer.apple.com/design/human-interface-guidelines/writing)
- [SF Symbols](https://developer.apple.com/design/human-interface-guidelines/sf-symbols)
- [Dark Mode](https://developer.apple.com/design/human-interface-guidelines/dark-mode)
- [Materials](https://developer.apple.com/design/human-interface-guidelines/materials)

### Microsoft Learn (Windows 10/11, Windows Server)

- [Windows 11 design principles](https://learn.microsoft.com/en-us/windows/apps/design/design-principles)
- [Design guidelines overview](https://learn.microsoft.com/en-us/windows/apps/design/guidelines-overview)
- [Design Windows apps](https://learn.microsoft.com/en-us/windows/uwp/design/)
- [Navigation design basics](https://learn.microsoft.com/en-us/windows/apps/design/basics/navigation-basics)
- [NavigationView](https://learn.microsoft.com/en-us/windows/apps/design/controls/navigationview)
- [Command bar](https://learn.microsoft.com/en-us/windows/apps/design/controls/command-bar)
- [App silhouettes](https://learn.microsoft.com/en-us/windows/apps/design/basics/app-silhouette)
- [Typography in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/typography)
- [Color in Windows](https://learn.microsoft.com/en-us/windows/apps/design/style/color)
- [Acrylic material](https://learn.microsoft.com/en-us/windows/apps/design/style/acrylic)
- [Mica material](https://learn.microsoft.com/en-us/windows/apps/design/style/mica)
- [Materials in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/materials)
- [Geometry in Windows](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/geometry)
- [Icons in Windows apps](https://learn.microsoft.com/en-us/windows/apps/design/style/icons)
- [Segoe MDL2 Assets icons](https://learn.microsoft.com/en-us/windows/apps/design/iconography/segoe-ui-symbol-font)
- [Guidelines for touch targets](https://learn.microsoft.com/en-us/windows/apps/design/input/guidelines-for-targeting)
- [Accessibility overview](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/accessibility-overview)
- [What's new in Windows 10, build 17763](https://learn.microsoft.com/en-us/windows/uwp/whats-new/windows-10-build-17763)
- [Windows 10 Home and Pro lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-10-home-and-pro)
- [Windows Server documentation](https://learn.microsoft.com/en-us/windows-server/)
- [Windows Server management documentation](https://learn.microsoft.com/en-us/windows-server/administration/)
- [Administer a Server Core server](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-administer)
- [Windows Admin Center overview](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview)
- [Windows security baselines](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines)
- [What's new in Windows Server 2025](https://learn.microsoft.com/en-us/windows-server/get-started/whats-new-windows-server-2025)

### GNOME, KDE, freedesktop.org, Linux

- [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)
- [GNOME HIG — Design Principles](https://developer.gnome.org/hig/principles.html)
- [GNOME HIG — Typography](https://developer.gnome.org/hig/guidelines/typography.html)
- [GNOME HIG — Keyboard](https://developer.gnome.org/hig/guidelines/keyboard.html)
- [GNOME HIG — Pointer & Touch](https://developer.gnome.org/hig/guidelines/pointer-touch.html)
- [GNOME HIG — Accessibility](https://developer.gnome.org/hig/guidelines/accessibility.html)
- [GNOME HIG — Header Bars](https://developer.gnome.org/hig/patterns/containers/header-bars.html)
- [GNOME HIG — Dialogs](https://developer.gnome.org/hig/patterns/feedback/dialogs.html)
- [GNOME HIG — Notifications](https://developer.gnome.org/hig/patterns/feedback/notifications.html)
- [KDE Human Interface Guidelines](https://develop.kde.org/hig/)
- [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/)
- [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
- [Desktop Notifications Specification](https://specifications.freedesktop.org/notification-spec/latest/)
- [freedesktop.org specifications](https://specifications.freedesktop.org/)
- [hier(7) — Linux filesystem hierarchy](https://man7.org/linux/man-pages/man7/hier.7.html)
- [systemd](https://systemd.io/)
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
- [systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

### Google / Android

- [Material Design 3](https://m3.material.io/)
- [Material 3 — Typography](https://m3.material.io/styles/typography/overview)
- [Material 3 — Color](https://m3.material.io/styles/color/overview)
- [Material 3 — Layout](https://m3.material.io/foundations)
- [Material 3 — Accessibility](https://m3.material.io/foundations/accessible-design/overview)
- [Android Design & Plan](https://developer.android.com/design)
- [Android mobile design guides](https://developer.android.com/design/ui/mobile)
- [Get started with adaptive apps](https://developer.android.com/develop/ui/compose/layouts/adaptive)
- [Android accessibility](https://developer.android.com/guide/topics/ui/accessibility)
- [Make apps more accessible](https://developer.android.com/guide/topics/ui/accessibility/apps)
- [Android 15 behavior changes](https://developer.android.com/about/versions/15/behavior-changes-15)
- [Android navigation](https://developer.android.com/guide/navigation)

---

### Document notes

- This document follows the structure and voice of the Apple HIG but applies its principles to non-Apple systems. It is not affiliated with or endorsed by Apple, Microsoft, the GNOME Foundation, KDE e.V., Google, or the Linux Foundation.
- Platform documentation changes frequently. Re-verify the linked pages when starting a new release, especially for Windows 10 lifecycle status, Android API-level behavior, and Linux desktop toolkit versions.
- Product names and trademarks belong to their respective owners.

*End of document.*
