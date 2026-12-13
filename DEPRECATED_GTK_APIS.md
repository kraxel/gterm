# Deprecated GTK / GDK / VTE APIs in gterm and gload (TODO List)

This document serves as a TODO list detailing remaining deprecated or legacy GTK, GDK, and VTE APIs in `gterm` and `gload` that need modernization. It is categorized by whether the changes can be done **while staying on GTK 3** or if they require upgrading to **GTK 4**.

---

## Executive Summary

The project currently uses **GTK 3** (`gtk+-3.0`) and **VTE 2.91** (`vte-2.91`). The items below represent remaining refactoring work to modernize the codebase for GTK 3 and prepare for a future GTK 4 migration.

---

## 1. Modernization TODOs (Can Be Done While Staying on GTK 3)

The following items can be refactored in GTK 3 without breaking compatibility or requiring GTK 4:

### 1.1 URI Opening (`gtk_show_uri_on_window`)
- **Location**: `gterm.c:211`
- **Current GTK 3 Code**:
  ```c
  gtk_show_uri_on_window(GTK_WINDOW(gt->window), url, gdk_event_get_time(event), NULL);
  ```
- **TODO**: `gtk_show_uri_on_window()` is deprecated in GTK 4.10+ (and `gtk_show_uri()` was deprecated in GTK 3.22 and again in GTK 4.10 in favor of `GtkUriLauncher`). Switch to GIO's `g_app_info_launch_default_for_uri_async()` (compatible with both GTK 3 and GTK 4), or `GtkUriLauncher` once on GTK 4.10+.

### 1.2 Widget Visibility (`gtk_widget_show_all` -> `gtk_widget_show`)
- **Locations**: `gterm.c:571`, `gload.c:241`
- **Current GTK 3 Code**: Calls `gtk_widget_show_all(gt->window)` or `gtk_widget_show_all(gl->window)`.
- **TODO**: Replace `gtk_widget_show_all()` with `gtk_widget_show()` and explicit child visibility (`gtk_widget_show()` on `gt->terminal` in `gterm.c`, and on `vbox`, `gl->label`, and `gl->graph` in `gload.c`). `gtk_widget_show_all()` was removed in GTK 4 where widgets are visible by default.

### 1.3 Widget Alignment / Packing (`gtk_label_set_xalign` -> `gtk_widget_set_halign`)
- **Location**: `gload.c:219`
- **Current GTK 3 Code**: `gtk_label_set_xalign(GTK_LABEL(gl->label), 0);`
- **TODO**: Replace `gtk_label_set_xalign()` with `gtk_widget_set_halign(gl->label, GTK_ALIGN_START)`, which works in GTK 3 and is the standard alignment approach in GTK 4.

---

## 2. Upgrade TODOs (Requires Upgrade to GTK 4)

The following changes **cannot** be fully converted in GTK 3 because the GTK 4 replacement APIs do not exist or differ incompatibly in GTK 3:

### 2.1 Build Dependencies (`gtk+-3.0` / `vte-2.91` -> `gtk4` / `vte-2.91-gtk4`)
- **Location**: `meson.build:9-10`
- **Reason / TODO**: Update `dependency('gtk+-3.0')` and `dependency('vte-2.91')` to `gtk4` and `vte-2.91-gtk4` when migrating to GTK 4.

### 2.2 Container API (`gtk_container_add` / `gtk_box_pack_start` -> `gtk_window_set_child` / `gtk_box_append`)
- **Locations**: `gterm.c:564`, `gload.c:211, 220, 239`
- **Reason / TODO**: `GtkContainer` and `gtk_box_pack_start()` were removed in GTK 4. Update `gtk_container_add()` to `gtk_window_set_child()`, and `gtk_box_pack_start()` to `gtk_box_append()` (using `gtk_widget_set_vexpand()` / `gtk_widget_set_hexpand()` on `gl->graph` to replace `expand=true, fill=true`).

### 2.3 Drawing Area Draw Signal & Styling (`"draw"` -> `gtk_drawing_area_set_draw_func`)
- **Locations**: `gload.c:133-188` (`gload_draw`), `gload.c:237-238`
- **Reason / TODO**:
  - The `"draw"` signal was removed in GTK 4 in favor of `gtk_drawing_area_set_draw_func()`.
  - `gtk_widget_get_allocated_width()` / `gtk_widget_get_allocated_height()` (`gload.c:142-143`) were removed in GTK 4; the `GtkDrawingAreaDrawFunc` callback receives `width` and `height` directly.
  - `gtk_widget_get_style_context()` and `gtk_style_context_get_color()` (`gload.c:141, 149`) are deprecated in GTK 4.10 in favor of `gtk_widget_get_color()`.

### 2.4 Window Geometry Hints & Resizing (`gtk_window_set_geometry_hints` / `gtk_window_resize`)
- **Locations**: `gterm.c:307-326` (`gterm_vte_geometry_hints`), `gterm.c:368, 374-375, 570`
- **Reason / TODO**: `gtk_window_set_geometry_hints()` and `GdkGeometry` were removed in GTK 4, and `gtk_window_resize()` (`gterm.c:375`) was replaced by `gtk_window_set_default_size()`. Replace with GTK 4 layout sizing / `gtk_window_set_default_size()` when upgrading to GTK 4.

### 2.5 Gestures, Event Controllers & GdkEvent Access
- **Locations**: `gterm.c:179-216`, `gterm.c:551-562`
- **Reason / TODO**:
  - `GtkGestureMultiPress` (`gtk_gesture_multi_press_new()` at `gterm.c:551`, cast in `gterm_vte_gesture_pressed()` at `gterm.c:179`) was renamed to `GtkGestureClick` (`gtk_gesture_click_new()`) in GTK 4.
  - `gtk_event_controller_key_new(gt->window)` (`gterm.c:558`) and gesture constructors take no widget argument in GTK 4 and must be attached via `gtk_widget_add_controller()`.
  - `gtk_gesture_get_last_event()` / `gdk_event_get_state()` / `gdk_event_get_time()` (`gterm.c:195, 197, 211`) and passing `GdkEvent*` to `vte_terminal_hyperlink_check_event()` / `vte_terminal_match_check_event()` (`gterm.c:206, 208`) must be updated to GTK 4's event controller state/time accessors and `vte-2.91-gtk4` coordinate-based check APIs (`vte_terminal_check_hyperlink_at()` / `vte_terminal_check_match_at()`).

### 2.6 Popover Menu Construction (`gtk_popover_new_from_model` -> `gtk_popover_menu_new_from_model`)
- **Location**: `gterm.c:498`
- **Reason / TODO**: `gtk_popover_new_from_model()` was removed in GTK 4. Replace with `gtk_popover_menu_new_from_model()` paired with `gtk_widget_set_parent()` (and `gtk_widget_unparent()` on cleanup).

### 2.7 Window Destroy Signal (`"destroy"` -> `"close-request"`)
- **Locations**: `gterm.c:531`, `gload.c:207`
- **Reason / TODO**: `GtkWidget::destroy` signal was removed in GTK 4. Replace with `GtkWindow::close-request` or rely on `GtkApplication` lifecycle handling (which exits automatically when the last window closes).

### 2.8 GTK Initialization (`gtk_init(&argc, &argv)`)
- **Location**: `gload.c:261`
- **Reason / TODO**: In GTK 4, `gtk_init()` takes no arguments (`argc`/`argv` were removed), and `GtkApplication` (`g_application_run()`) already initializes GTK automatically (as done in `gterm.c`).

---

## 3. TODO Summary Matrix

| API / Feature | Current Code | Target / Replacement | Target GTK Version |
|---|---|---|:---:|
| **URI Opening** | `gtk_show_uri_on_window()` | `g_app_info_launch_default_for_uri_async()` / `GtkUriLauncher` | **GTK 3 / 4** |
| **Widget Showing** | `gtk_widget_show_all()` | `gtk_widget_show()` + explicit child visibility | **GTK 3 / 4** |
| **Label Alignment** | `gtk_label_set_xalign()` | `gtk_widget_set_halign()` | **GTK 3 / 4** |
| **Build Dependencies** | `gtk+-3.0`, `vte-2.91` | `gtk4`, `vte-2.91-gtk4` | **GTK 4** |
| **Box Packing** | `gtk_container_add()`, `gtk_box_pack_start()` | `gtk_window_set_child()`, `gtk_box_append()` | **GTK 4** |
| **Drawing Area & Style** | `"draw"`, `gtk_widget_get_allocated_*()`, `GtkStyleContext` | `gtk_drawing_area_set_draw_func()`, `gtk_widget_get_color()` | **GTK 4** |
| **Geometry Hints & Resize** | `gtk_window_set_geometry_hints()`, `gtk_window_resize()` | Layout sizing / `gtk_window_set_default_size()` | **GTK 4** |
| **Gestures & Controllers** | `GtkGestureMultiPress`, `gtk_event_controller_key_new(w)`, `GdkEvent*` | `GtkGestureClick`, `gtk_widget_add_controller()`, coordinate checks | **GTK 4** |
| **Popover Menu** | `gtk_popover_new_from_model()` | `gtk_popover_menu_new_from_model()` + `gtk_widget_set_parent()` | **GTK 4** |
| **Window Destroy** | `GtkWidget::destroy` signal | `GtkWindow::close-request` / `GtkApplication` lifecycle | **GTK 4** |
| **GTK Init** | `gtk_init(&argc, &argv)` | `gtk_init()` / omit (`GtkApplication` initializes GTK) | **GTK 4** |
