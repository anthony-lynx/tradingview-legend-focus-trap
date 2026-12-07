# Trading Platform 33.1.0 keyboard focus trap

This page reproduces the reported keyboard focus trap with the self-hosted
Trading Platform 33.1.0 widget. The licensed `charting_library/` and
`datafeeds/` directories are intentionally excluded from Git. Put both
directories from your licensed 33.1.0 distribution beside `index.html` before
running the page.

## Run

Serve this directory over HTTP using any server, then open the served page in a
browser. Do not open `index.html` directly with `file://`.

The page defaults to the reported configuration: `accessible_keyboard_shortcuts`
enabled and the header, legend, toolbars, context menus, scrolling, zooming, and
control bar disabled. The links above the chart provide control cases:

- **Legend enabled** enables only `legend_widget`.
- **Keyboard shortcuts disabled** removes `accessible_keyboard_shortcuts`.

## Reproduce

1. Wait for the chart to finish loading.
2. Focus **Before chart**, then press Tab to enter the chart's keyboard
   navigation.
3. Keep pressing Tab and note whether **After chart** receives focus.
4. Repeat with Shift+Tab and note whether focus returns to **Before chart**.

