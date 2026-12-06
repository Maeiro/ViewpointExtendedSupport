# Viewpoint Extended Support

Optional compatibility bridge for Viewpoint on Project Zomboid Build 42.

Current version: 0.4.60.

The mod uses ZombieBuddy's ByteBuddy runtime patching API and does not modify the Viewpoint JAR. It adds vehicle camera switching, optional cascading Viewpoint interaction menus, Simple Context Menu Icons integration, hold-to-use free mouse mode, UI cursor activation, Ergonomic UI integration, and cursor/reticle visibility that follows the actual free-cursor state. Viewpoint controls mouse and reticle visibility while driving. Hold-to-use free mouse mode is enabled by default on Mouse Button 3; its configurable bind can use Shift, Ctrl, Alt, or combinations. Hold-to-use free mouse mode leaves Viewpoint's middle-mouse cursor toggle intact. Firearm aiming, targeting, and projectile visuals are left entirely to Viewpoint.

Vehicle camera mode defaults to keeping the previous view while in a vehicle. The selected view is applied on vehicle entry instead of being forced every frame, preventing first-person camera shake. Viewpoint starts automatically when entering a save by default; both defaults can be changed in Mod Options.

When cascading interaction menus are enabled, grouped actions open a nested list with a `< Back` entry; final actions still run through Viewpoint's original handlers. The setting is enabled by default and can be changed in the mod options.

While the vanilla or Ergonomic UI inventory is open, Viewpoint's interaction menu is hidden and the inventory takes priority for mouse-wheel scrolling. Disable `Hide Viewpoint menu and reserve scroll for inventory` in the mod options to keep the Viewpoint menu and its scrolling available while the inventory is open. Collapsing an inventory restores access to interaction options and releases cursor ownership from a collapsed Ergonomic UI panel. The setting is enabled by default.

When ProximityInventory is installed, `Only auto-expand ProximityInventory in Viewpoint UI` keeps its combined nearby inventory expanded and folds other nearby containers when they first appear. Players can expand those containers manually. This option is disabled by default.

When ProjectRPGExpanded is installed, its player HUD, portrait, battery panel and level badge hide while the Viewpoint UI inventory screen is open. The HUD returns according to the PDA's own visibility settings when closed. `Hide PDA player HUD in Viewpoint inventory` is enabled by default in Mod Options. This integration does not require Extraction Mode.

Automatic UI cursor support centers the mouse once when an inventory or supported menu opens. It stays free while the interface remains open; reopening the interface centers it again without restoring old cursor positions.

When Wolf Extraction Quest is installed, its Extraction Tracker starts closed whenever a save is loaded. This behavior can be changed in the mod options; the tracker can still be opened manually in-game.

By default, Viewpoint builds the full interaction menu when you look at an interactable object. The optional `Show View options before building interaction menus` setting replaces it with a single `View options` row and builds the full menu after selection.

Nearby Viewpoint interaction targets can be cycled with the Left and Right arrow keys or Alt+mouse wheel by default. The scroll modifier and arrow keys can be changed in the mod options.

The Viewpoint target outline can be disabled in the mod options. It remains enabled by default.

Viewpoint starts automatically when entering a save by default. This can be disabled in the Startup section of Mod Options; skipping the setup screen remains an independent option and is disabled by default.

Container contents appear in the main interaction list by default. They can be collapsed into a separate submenu for each container through Mod Options.

Viewpoint interaction rows retain icons attached to the original vanilla context-menu actions, including item-specific textures supplied through `itemForTexture` in nested actions. When Context Menu Icons Core and an icon pack are active, matching pack icons are also used as a fallback; the core mod is optional.

When Neat Lockpicking is installed, its PickLock and crowbar actions appear directly in Viewpoint's interaction list for eligible locked doors. The integration follows Neat Lockpicking's normal tool, skill, and fatigue requirements; Neat Lockpicking remains optional.

Vehicle camera behavior is a single selection: disabled, force third person in the vehicle and return to first person on exit, or preserve the view used before entering both in and out of the vehicle.

When Companion Dogs is installed, its companion name tags are positioned using Viewpoint's camera projection. This optional integration does not change the dog's threat detection.

One-bit PNG clothing masks are decoded through Java's standard image reader, preserving compatibility with clothing mods that ship masks the Viewpoint decoder cannot read.

Character scene capture is deferred for a frame when a static model's placement transform is not ready. The capture is retried automatically on later frames, preventing a missing transform from reaching Viewpoint's scene builder as a null matrix.

Dependencies:

- ZombieBuddy 2.3.0 or newer
- Viewpoint
