# Info

Add a small hover-only helper note to any row by chaining `.Info(...)` onto the entry. The help text is not shown all the time; it is revealed only when the mouse is over the tiny `i` badge or the popup itself.

This keeps each row compact while still exposing a short, inline explanation when the player needs it.

## Usage

```csharp
new ToggleEntry("Enable Feature", () => _enabled, v => _enabled = v, "Enabled")
    .Info("Turns the feature on or off for this profile.");

new SliderEntry("Speed", () => _speed, v => _speed = v, 0f, 10f, v => $"{v:F1}", "Speed")
    .Info("Higher values increase movement speed while sprinting.");

new KeyEntry("Hotkey", () => _hotkey, v => _hotkey = v, "Hotkey")
    .Info("Used to toggle the feature while playing.");

new HeaderEntry("General")
    .Info("Core gameplay settings for this mod.");
```

## Notes

- `.Info(...)` is defined on `ConfigEntry`, so it works for rows that inherit from the shared base class.
- Header, toggle, slider, key, button and choice rows all support it.
- The badge sits beside the row label so it does not overlap the value/control area.
- The text should stay short and direct; it is meant as a quick helper, not a full paragraph.
- A row can have either a help note or no help note; there is no extra setup, custom UI or special row implementation required.

## Behaviour

- A small `i` badge appears beside the label.
- Moving the mouse over that badge opens a tooltip popup.
- Moving the mouse over the popup keeps it visible until the pointer leaves the badge/popup area.
- The text is hidden by default and only appears while hovered.
