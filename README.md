# Flutter `Center` Widget Demo

The `Center` widget positions a single child in the middle of the available space, optionally scaling its own size relative to that child via `widthFactor`/`heightFactor`.

## Run Instructions

```bash
flutter pub get
flutter run -d chrome   # or: flutter run -d linux / -d macos / -d windows
```

The app opens straight into the demo screen (`lib/center_demo.dart`), which centers a purple "Hello World!" box under a purple `AppBar`.

## Attributes Demonstrated

1. **`child`**
   - Default: none — `Center` renders empty if no child is given.
   - Live change (in class): swapped a plain `Text` for a padded, colored `Container` wrapping a `Text`.
   - Effect: `child` is the only thing `Center` actually positions, so changing it changes what appears in the middle of the screen.
   - Why adjust it: it's how you decide *what* content gets centered — any single widget can be dropped in.

2. **`widthFactor`**
   - Default: `null` — `Center` expands to fill all available width from its parent.
   - Live change (in class): set to `2.0`.
   - Effect: `Center`'s own width becomes `2x` the child's width, so the child stays centered inside a larger, proportionally-sized box instead of the full parent width.
   - Why adjust it: gives the child a defined, content-relative width without hardcoding pixel values — useful for wrapping tight layouts.

3. **`heightFactor`**
   - Default: `null` — `Center` expands to fill all available height from its parent.
   - Live change (in class): set to `1.5`.
   - Effect: same idea as `widthFactor` but along the vertical axis — `Center`'s height becomes `1.5x` the child's height.
   - Why adjust it: lets you constrain vertical space relative to content, e.g. inside a `Column` where you don't want `Center` to greedily take all remaining height.

## Screenshot

![Center widget demo — purple AppBar with a centered "Hello World!" box](screenshots/center_widget_demo.png)

## Presentation Date

In-class demo presented on **2026-06-08**.
