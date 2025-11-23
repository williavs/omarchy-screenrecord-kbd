# omarchy-screenrecord-kbd

Keyboard-friendly screen recorder for Hyprland. Made for my Omarchy setup - you'll probably need to tweak it.

## What it does

Super+S toggles recording. That's it.

## Setup

This is configured for my machine. You'll need to adjust:

- Line 23: `nautilus` → your file manager
- Line 5: Output directory (defaults to ~/Videos)
- Line 35: `gpu-screen-recorder` settings for your hardware/preferences

For Omarchy, add this to `~/.config/hypr/bindings.conf`:

```conf
unbind = SUPER, S
bindd = SUPER, S, Toggle screen recording, exec, screenrecord-kbd
```

The unbind prevents conflict with Omarchy's default scratchpad toggle.

## Dependencies

- gpu-screen-recorder
- hyprctl, jq
- File manager (I use nautilus)
