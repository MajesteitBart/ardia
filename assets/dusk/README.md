# Dusk for Ardia on Windows

The Windows host enables Dusk before loading settings. A new profile starts with a 356 px right sidebar, the address field in the sidebar and dark browser controls. Adaptive Dark Mode stays off. Websites keep their own colors and can follow the system setting.

Saved settings win. For an existing profile choose dark appearance, right sidebar and the sidebar address bar, and clear the profile's own background so the Dusk backdrop shows. Turn off element outlines and selected tab glow. A custom profile background or theme file takes precedence over the corresponding defaults. To compare against upstream, launch a separate test profile with `ARDIA_DUSK=0`. Changing this flag never resets saved settings.

## What to carry forward

* Edit colors, type and spacing in [dusk.json](../../crates/ardia-theme/src/dusk.json). The [theme module](../../crates/ardia-theme/src/dusk.rs) holds the backdrop and activation flag. The Windows host registers Inter and selects grayscale text rendering. The font comes from the Latin variable Inter 5.3.2 package from Fontsource, converted from WOFF2 to TrueType. See [the font license](OFL.txt).
* The menu, minimize, maximize and close controls sit flush in the top right corner in every layout, in Settings and in Little Ardia. The [corner module](../../crates/ardia-ui/src/window/caption_buttons/trailing_corner.rs) owns their position and the [theme module](../../crates/ardia-theme/src/dusk.rs) their size. Tabs, toolbar buttons and the right sidebar's header reserve room for them. A layout without a tab strip, toolbar or right sidebar at the top gets a 40 px title band, so the controls never cover a page. Keep upstream window actions, hit testing and full-screen behavior.
* Settings, menus, dialogs, the import window and internal pages take their colors from the same roles. Settings draws its navigation on the Dusk gradient with line icons. The accent is violet.
* Settings hides the tab indicator where tab containers aren't available, because it only marks container tabs.
* The sidebar overflow menu uses Ardia's tab search and a single panel for history. Other menus use the upstream placement rules.
* The sidebar address field rests on the `urlPill` role and bookmarks with a star. The divider under the pinned apps is solid, pinned favicons draw at 20 px, and dark favicons that would get a contrast plate draw as white marks in the pinned grid and tab rows.

## Update the fork

Keep the fork's main branch available for upstream. From a clean checkout of this fork, integrate upstream on a new branch so the previous Dusk build stays available during testing.

```powershell
git fetch origin windows/dusk
git switch -c update/dusk origin/windows/dusk
git fetch --no-tags https://github.com/ardia-browser/ardia.git main
git merge FETCH_HEAD
cargo test --locked -p ardia-theme -p ardia-ui --lib -- dusk window_buttons caption_buttons context_menu settings_containers
node scripts/gpui-invariants.test.mjs
```

Resolve conflicts by keeping upstream behavior and reapplying only missing Dusk changes. Remove any override that upstream now provides. Use a fresh output directory for each build. These commands create an x64 development build from the engine pinned by the updated checkout.

```powershell
$out = "target/dusk-$(git rev-parse --short HEAD)"
./scripts/windows/fetch-engine.ps1 -Cpu x64 -Out "$out/engine"
$env:CARGO_TARGET_DIR = "$PWD/target/dusk"
cargo build --locked -p ardia-app-host
./scripts/windows/assemble-gpui.ps1 -Engine "$out/engine" -AppDll "$env:CARGO_TARGET_DIR/debug/ardia_app_host.dll" -Out "$out/app" -TestBuild
```

Use the [hidden test workflow](../../.agents/guides/verification.md) with a fresh data directory. Check the right edge at 160 and 356 px, a left sidebar, tabs on top, a hidden sidebar, Settings, tab search, history and Back. Compare a light webpage with the dark frame and confirm a saved left sidebar stays left. After verification, fast-forward the fork's Dusk branch to the tested update. The development build does not track official releases automatically.
