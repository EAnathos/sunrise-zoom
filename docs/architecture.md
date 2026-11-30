# Architecture notes

## Decisions

- Mod side: client only. The server does not install, configure, or enforce the local zoom behavior.
- Activation: selectable between replacing vanilla spyglass zoom (default) and a hold-style, rebindable key.
- Magnification: apply a render-time FOV ratio for the selected input; in key mode, suspend key zoom while the spyglass is in use so the two modes do not stack, and let the wheel adjust the native spyglass FOV instead.
- Settings: Sunrise's owner-bound client settings, shown on the mod's own Options > Mods page.
- Scroll magnification: an optional off-by-default setting lets the wheel adjust magnification while a zoom is active. It is a transient adjustment, not a new activation mode: it resets when zoom ends and is not written back to the settings.
- Animation: a small reversible transition controller sampled from the render-time FOV hook.
- Dependencies: pinned Sunrise mod API only.

## Verified SDK behavior

For the pinned build in `sunrise-mod.toml`:

- `ComputeFovModifierEvent.player.using` exposes whether the local player is using a spyglass.
- `compute_fov_modifier` runs once per client tick before the zoom stage; use it to retarget the transition without changing vanilla gameplay input.
- `compute_fov` receives world FOV after normal calculation and the zoom stage, before projection/Nausea. It also runs for near-plane overlays. Hand/HUD FOV uses another path.
- The `zoom` hook cannot replace the scope behavior: Sunrise documents that the spyglass's own view wins over a native mod's requested `Zoom`.
- Owner-bound key mappings are registered with `Registrar::register_key_mapping` and read through `ClientHost::is_down`.
- Settings can be registered with `Registrar::register_setting` and read through the client host's typed `setting_bool`, `setting_choice`, and `setting_f64` methods.

## Wheel input

`mouse_scrolling` is a cancellable client hook that runs after wheel accumulation and before gameplay hotbar/spectator handling. `accumulated[1]` gives whole vertical steps, with `scroll[1]` as the scaled fallback for wheels that report only fractional movement. While a zoom is active and the scroll setting is on, the mod converts steps into a multiplicative magnification adjustment, retargets the existing transition, and cancels the event so the hotbar stays still. Scoping counts as an active zoom in both modes: in spyglass mode the adjustment scales the mod's replacement FOV, and in key mode it scales the native spyglass FOV relative to vanilla's 10× factor. With the setting off or no zoom active, the hook returns `Flow::Continue` and vanilla scrolling is untouched.

Adjusted magnification is clamped to 2–40×. The 40× ceiling keeps the animated FOV above Sunrise's one-degree floor for ordinary player FOVs; `compute_fov` still clamps its final output. Clamping is folded back into the stored step count so the first scroll in the opposite direction responds immediately.

The API hook catalog is available through `cargo sunrise-mod hooks <term> --all`.

## FOV replacement calculation

Vanilla applies a spyglass FOV factor of approximately `0.1`, equivalent to about 10× magnification. Sunrise eases its camera FOV modifier toward that value over several ticks, so the incoming FOV is not immediately the fully scoped value. Dividing the first scoped frames by `0.1` causes a large temporary FOV spike.

In spyglass replacement mode, the mod stores the latest ordinary rendered FOV before scoping starts. While entering or leaving scope, it applies the animated factor to that stable baseline rather than trying to reconstruct it from Sunrise's still-easing scoped FOV. This keeps the configured transition duration in control of the visible zoom and avoids the distorted first frames. If the player starts scoping before any ordinary FOV callback has run, the first scoped callback becomes the fallback baseline. Key mode leaves the native spyglass FOV path in charge so zooms do not stack; wheel adjustments are applied on top of its FOV as a relative factor.

Output is clamped to Sunrise's accepted 1–179 degree range to avoid a rejected callback and abrupt fallback at high magnification. Unrelated camera effects and practical magnification limits still need an in-game check on the pinned build.

The transition stores the current ratio and target ratio. If the target changes during an animation, it starts from the value currently shown, avoiding a jump. The controller is sampled from `compute_fov` so frame rendering is not limited to the client tick rate.

## Component boundaries

| File | Responsibility |
| --- | --- |
| `src/lib.rs` | Hook and key registration, settings, activation detection, wheel adjustment, FOV adapter. |
| `src/animation.rs` | Reversible time-based transition and easing. |
| `assets/sunrise_zoom/lang/en_us.json` | Settings labels and tooltips. |

Keep the animation controller independent from Sunrise events. Avoid private game internals, server hooks, networking, and a second activation input for zoom.

## Mouse turning

Sunrise's `zoom` hook accepts one turn scale for both look axes, but filters out zooms whose FOV factor is exactly `1`. In key mode, return a non-smooth zoom with a near-neutral `1.001` factor and the current animated zoom factor as its turn scale. `compute_fov` cancels the placeholder factor and applies the real animated FOV factor. This slows horizontal and vertical looking in proportion to magnification, eases the slowdown in and out, and leaves the user's sensitivity setting unchanged. The hook is inactive in spyglass mode and while the spyglass is in use, so its native turning behavior remains in charge there.

## Known checks before release

- Confirm the pinned build's actual vanilla spyglass FOV factor is 0.1.
- Verify both activation modes, key rebinding, configured magnification, FOV-altering effects, and optional wheel adjustment.
- Verify the wheel setting is off by default, works while scoping in both modes and while key zooming, does not move the hotbar while zooming, resets on release, and leaves normal scrolling untouched when off.
- Verify `compute_fov` output remains within Sunrise's accepted finite 1–179 degree range.
- Verify fast transitions, release/re-scope reversals, player/world changes, hand rendering, overlays, and non-spyglass views.
- Verify client-only installation on a multiplayer server and document server rule responsibility.
